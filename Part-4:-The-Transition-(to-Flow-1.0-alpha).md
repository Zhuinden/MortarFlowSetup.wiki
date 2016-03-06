[Reddit link here](https://www.reddit.com/r/androiddev/comments/48mz58/abandoning_the_activity_stack_with_flow_10alpha/)

# There's no Path anymore, and no FlowDelegate, and no PathContainer. What on earth is left?

Well, there's `Flow`, and knows more things than ever, including the viewstate persistence management that the `SimplePathContainer` used to do, and it can still set up ~~states~~ I mean keys for your application to determine your current ~~state~~ key (the hell is up with the naming... whatever).

The Flow's ~~History.Entry~~ `State` also now has an additional slot for a `Bundle`, which used to be a problem as you HAD to put your Presenter's Bundle into the Path itself and save it out along the Path as a Parcelable. Now it has its own slot in the Flow History stack! That's nifty. If you can get your Bundle in there, anyways.

And now the `Path` has merged into `TreeKey` (which tries to use the `elements()` to be part of an interface, which is interesting because `elements()` never actually worked; and there's also `MultiKey` if that's what you need which seems to provide shared services bound to a given key).

And there's also Flow Services which allow you to bind a given service to a given key using a ServiceFactory, which can bind the ability to provide anything you want from Flow's Managed Services, which are reference counted or so.

```java
     editor = Flow.getService(FlowServices.CONTACT_EDITOR, context);
```

To use the `Flow Services`, you shouldn't specify your own `Flow.Dispatcher` (now called `Dispatcher`, just like that), instead you must have a `KeyDispatcher` configured for you, which [manages the creation](https://github.com/square/flow/blob/master/flow/src/main/java/flow/KeyDispatcher.java#L89) of [`FlowContextWrapper`s](https://github.com/square/flow/blob/master/flow/src/main/java/flow/FlowContextWrapper.java) using [`traversal.createContext()`](https://github.com/square/flow/blob/master/flow/src/main/java/flow/Traversal.java#L43-L45) and you don't have to do that yourself).

## Have you actually figured all of this out yet?

Nope! The [Flow Services](https://github.com/square/flow/blob/master/flow-sample-tree/src/main/java/flow/sample/tree/FlowServices.java) are a mystery to me at this time, all I know is that that's where you're supposed to bind your MortarScopes instead of hacking it in using your own ContextWrappers using a `ScreenScoper` and a `MortarScreenSwitcherFrame`.

I'm also not sure about `MultiKeys` yet, as they're only really used in Flow Services, and [you get additional `incomingContexts` for all keys that you determined in your `MultiKey`](https://github.com/square/flow/blob/master/flow/src/main/java/flow/KeyDispatcher.java#L77-L87). Essentially it makes a `KeyDispatcher` create multiple contexts for you, with which you can create multiple views and manage them to your liking. Anyways, that's out of scope for this article.

## ....sooo what do you have then?

A sample where state is preserved, and you can switch between two custom views!

### Is that really an achievement?

YES

# So how does it work?

Well, you have to install the new Flow `InternalLifecycleIntegration`.


```java
    @Override
    protected void attachBaseContext(Context baseContext) {
        Log.i(TAG, "Attaching base context");
        baseContext = Flow.configure(baseContext, this) //
                .keyParceler(new KeyParceler() { //
                    @Override
                    public Parcelable toParcelable(Object key) {
                        return (Parcelable) key;
                    }

                    @Override
                    public Object toKey(Parcelable parcelable) {
                        return parcelable;
                    }
                }) //
                .defaultKey(new WelcomeKey()) //
                .dispatcher(KeyDispatcher.configure(this, new MainKeyChanger(this)).build()) //
                .install(); //
        super.attachBaseContext(baseContext);
    }
```

And you have to override the `onBackPressed()` so that Flow manages the backstack

```java
    @Override
    public void onBackPressed() {
        if(!Flow.get(this).goBack()) {
            super.onBackPressed();
        }
    }
```

Importantly, you have to specify a `KeyDispatcher`

```java      
    .dispatcher(KeyDispatcher.configure(this, new MainKeyChanger(this)).build()) //
```

Which is NOT your own `Flow.Dispatcher`, but one provided by Flow itself.

You also have to specify a `KeyChanger`, which is essentially what manages the top of the traversal for you. This will turn into an interface which would be implemented by my activity, but currently what came from Gradle was an abstract class, so I had to be a bit more hacky about it.

Anyways, the `KeyChanger` is what is given the `State` objects that store what was in `History` previously. It has the hooks for saving the view state (Flow-Path-style), the Key itself (the Path, essentially), and also a slot for a Bundle which can store your view's custom state without making it a `BaseSavedState`. The `KeyChanger` implementation needs to manage these states, and also swapping out the view corresponding from one Key to another. 

(Sidenote: the implementation I came up with [eerily resembles the previous implementation of the SimplePathContainer](https://github.com/square/mortar/blob/master/mortar-sample/src/main/java/com/example/mortar/screen/SimplePathContainer.java#L49-L75). Especially if you compare it to the new key changer that also does animations, it's at the bottom of the article.)

```java
    static class MainKeyChanger
            extends KeyChanger {
        private static final String TAG = "MainKeyChanger";

        private MainActivity mainActivity;

        MainKeyChanger(MainActivity mainActivity) {
            this.mainActivity = mainActivity;
        }

        @Override
        public void changeKey(State outgoingState, State incomingState, Direction direction, Map<Object, Context> incomingContexts, TraversalCallback callback) {
            Log.i(TAG, "Change Key: [" + outgoingState + "] - [" + incomingState + "]");
            LayoutClassKey layoutClassKey = incomingState.getKey();
            if(outgoingState != null && mainActivity.root.getChildAt(0) != null) {
                Log.i(TAG, "Persisting outgoing state for " + mainActivity.root.getChildAt(0));
                View previousView = mainActivity.root.getChildAt(0);
                outgoingState.save(previousView);
                if(previousView instanceof Bundleable) {
                    Log.i(TAG, "Persisting state to bundle for " + mainActivity.root.getChildAt(0));
                    outgoingState.setBundle(((Bundleable) previousView).toBundle());
                }
            }
            mainActivity.root.removeAllViews();
            Context internalContext = incomingContexts.get(layoutClassKey);
            LayoutInflater layoutInflater = (LayoutInflater) internalContext.getSystemService(LAYOUT_INFLATER_SERVICE);
            layoutInflater.inflate(layoutClassKey.getLayout(), mainActivity.root, true);
            Log.i(TAG, "Restoring view state for " + mainActivity.root.getChildAt(0));
            incomingState.restore(mainActivity.root.getChildAt(0));
            if(mainActivity.root.getChildAt(0) instanceof Bundleable) {
                Log.i(TAG, "Restoring state from bundle for " + mainActivity.root.getChildAt(0));
                ((Bundleable) mainActivity.root.getChildAt(0)).fromBundle(incomingState.getBundle());
            }
            callback.onTraversalCompleted();
        }
    }
```

I'm essentially just swapping out custom views in my `Root` which is a normal RelativeLayout, not a MortarScreenSwitcherFrame nor a SimplePathContainer or anything.

The hacky-tacky part is that `onSaveInstanceState()` doesn't save out the Bundle for you, so you have to do it yourself. With package-internal API. I wonder how long it'll remain that way and where I'll need to adjust once it changes from alpha-status. Oh well.
    
```java
    package flow;
    
    import android.app.Activity;
    import android.view.View;
    
    import com.zhuinden.flow_alpha_project.Bundleable;
    
    /**
     * Created by Zhuinden on 2016.03.02..
     */
    public class ForceBundler {
        public static void saveToBundle(Activity activity, View... activeViews) {
            InternalLifecycleIntegration internalLifeCycleIntegration = InternalLifecycleIntegration.find(activity);
            if(internalLifeCycleIntegration != null) {
                KeyManager keyManager = internalLifeCycleIntegration.keyManager;
                for(View view : activeViews) {
                    State state = keyManager.getState(Flow.getKey(view));
                    state.save(view);
                    if(view instanceof Bundleable) {
                        state.setBundle(((Bundleable) view).toBundle());
                    }
                }
            }
        }
    }
```

Which you can call in `onSaveInstanceState()`

```java
    @Override
    protected void onSaveInstanceState(Bundle outState) {
        Log.i(TAG, "Calling onSaveInstanceState()");
        ForceBundler.saveToBundle(this, root.getChildAt(0));
        super.onSaveInstanceState(outState);
    }
```

Voila! Now it works and you can bind your Custom Views in for your Keys. 

```java
    /**
     * Created by Zhuinden on 2016.03.02..
     */
    public class WelcomeKey
            extends LayoutClassKey //equals, hashcode based on class of key
            implements Parcelable {
        public WelcomeKey() {
        }
    
        protected WelcomeKey(Parcel in) {
        }
    
        @Override
        public int describeContents() {
            return 0;
        }
    
        @Override
        public void writeToParcel(Parcel dest, int flags) {
    
        }
    
        public static final Creator<WelcomeKey> CREATOR = new Creator<WelcomeKey>() {
            @Override
            public WelcomeKey createFromParcel(Parcel in) {
                return new WelcomeKey(in);
            }
    
            @Override
            public WelcomeKey[] newArray(int size) {
                return new WelcomeKey[size];
            }
        };
    
        @Override
        public int getLayout() {
            return R.layout.path_welcome;
        }
    }
```

And then the corresponding view:

```java
    public class WelcomeView
            extends LinearLayout
            implements Bundleable {
        private static final String TAG = "WelcomeView";
    
        public WelcomeView(Context context) {
            super(context);
            init(context);
        }
    
        public WelcomeView(Context context, AttributeSet attrs) {
            super(context, attrs);
            init(context);
        }
    
        public WelcomeView(Context context, AttributeSet attrs, int defStyleAttr) {
            super(context, attrs, defStyleAttr);
            init(context);
        }
    
        @TargetApi(21)
        public WelcomeView(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {
            super(context, attrs, defStyleAttr, defStyleRes);
            init(context);
        }
    
        private void init(Context context) {
        }
    
        State state;
    
        @Override
        protected void onFinishInflate() {
            super.onFinishInflate();
            if(!isInEditMode()) {
                WelcomeKey welcomeKey = Flow.getKey(this);
                Log.i(TAG, "Obtained key: " + welcomeKey);
            }
            findViewById(R.id.welcome_button).setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    Flow.get(v).set(new OtherKey());
                }
            });
    
            findViewById(R.id.welcome_setstate1).setOnClickListener(new OnClickListener() {
                @Override
                public void onClick(View v) {
                    state = State.STATE_1;
                    Log.i(TAG, "Set state " + state.name());
                }
            });
            findViewById(R.id.welcome_setstate2).setOnClickListener(new OnClickListener() {
                @Override
                public void onClick(View v) {
                    state = State.STATE_2;
                    Log.i(TAG, "Set state " + state.name());
                }
            });
            findViewById(R.id.welcome_setstate3).setOnClickListener(new OnClickListener() {
                @Override
                public void onClick(View v) {
                    state = State.STATE_3;
                    Log.i(TAG, "Set state " + state.name());
                }
            });
            if(state == null) {
                state = State.STATE_1;
            }
            Log.i(TAG, "Post-inflation state is " + state);
        }
    
        @Override
        public Bundle toBundle() {
            Log.i(TAG, "Saving state " + state.name() + " to bundle");
            Bundle bundle = new Bundle();
            bundle.putString("STATE", state.name());
            return bundle;
        }
    
        @Override
        public void fromBundle(@Nullable Bundle bundle) {
            if(bundle != null) {
                state = State.valueOf(bundle.getString("STATE", State.STATE_1.name()));
                Log.i(TAG, "Restored state " + state.name() + " from bundle");
            } else {
                Log.i(TAG, "Bundle is null on restore");
            }
        }
    
        enum State {
            STATE_1,
            STATE_2,
            STATE_3;
        }
    }
```


You can find the code for this in [my Flow 1.0 Alpha project.](https://github.com/Zhuinden/First-Flow-Alpha-Project/tree/master/app/src/main/java)

## But I see you added a bit to your `MainActivity` after finishing this article!

Yep, I added Segue animation from the SimplePathContainer. Now my `KeyChanger` implementation is more hideous than ever.

Alas, it is a price we must all pay. Here you can see the new KeyChanger that does Segue animation as well.

```java
    static class MainKeyChanger
            extends KeyChanger {
        private static final String TAG = "MainKeyChanger";

        private MainActivity mainActivity;

        MainKeyChanger(MainActivity mainActivity) {
            this.mainActivity = mainActivity;
        }

        @Override
        public void changeKey(State outgoingState, State incomingState, final Direction direction, Map<Object, Context> incomingContexts, final TraversalCallback callback) {
            Log.i(TAG, "Change Key: [" + outgoingState + "] - [" + incomingState + "]");

            final View previousView = mainActivity.root.getChildAt(0);
            if(outgoingState != null && previousView != null) {
                Log.i(TAG, "Persisting outgoing state for " + previousView);
                outgoingState.save(previousView);
                if(previousView instanceof Bundleable) {
                    Log.i(TAG, "Persisting state to bundle for " + previousView);
                    outgoingState.setBundle(((Bundleable) previousView).toBundle());
                }
            }

            LayoutClassKey newKey = incomingState.getKey();
            Context internalContext = incomingContexts.get(newKey);
            LayoutInflater layoutInflater = (LayoutInflater) internalContext.getSystemService(LAYOUT_INFLATER_SERVICE);
            final View newView = layoutInflater.inflate(newKey.getLayout(), mainActivity.root, false);

            Log.i(TAG, "Restoring view state for " + newView);
            incomingState.restore(newView);
            if(newView instanceof Bundleable) {
                Log.i(TAG, "Restoring state from bundle for " + newView);
                ((Bundleable) newView).fromBundle(incomingState.getBundle());
            }

            if(direction == Direction.REPLACE) {
                if(previousView != null) {
                    mainActivity.root.removeView(previousView);
                }
                mainActivity.root.addView(newView);
                callback.onTraversalCompleted();
            } else {
                mainActivity.root.addView(newView);
                ViewUtils.waitForMeasure(newView, new ViewUtils.OnMeasuredCallback() {
                    @Override
                    public void onMeasured(View view, int width, int height) {
                        Animator animator = createSegue(previousView, newView, direction);
                        animator.addListener(new AnimatorListenerAdapter() {
                            @Override
                            public void onAnimationEnd(Animator animation) {
                                if(previousView != null) {
                                    mainActivity.root.removeView(previousView);
                                }
                                callback.onTraversalCompleted();
                            }
                        });
                        animator.start();
                    }
                });
            }
        }

        private Animator createSegue(View from, View to, Direction direction) {
            boolean backward = direction == Direction.BACKWARD;
            int fromTranslation = backward ? from.getWidth() : -from.getWidth();
            int toTranslation = backward ? -to.getWidth() : to.getWidth();

            AnimatorSet set = new AnimatorSet();

            set.play(ObjectAnimator.ofFloat(from, View.TRANSLATION_X, fromTranslation));
            set.play(ObjectAnimator.ofFloat(to, View.TRANSLATION_X, toTranslation, 0));

            return set;
        }
    }
```

Yes, I know. [It was never pretty.](https://github.com/square/mortar/blob/master/mortar-sample/src/main/java/com/example/mortar/screen/SimplePathContainer.java#L77-L97)

### Warning. There's an issue on Github you should be wary of in Flow 1.0-alpha.

https://github.com/square/flow/issues/175#issuecomment-192889844