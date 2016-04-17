[Reddit link here](https://www.reddit.com/r/androiddev/comments/4f1trg/abandoning_the_activity_stack_with_flow_10_alpha/)

# I see you're up to yet another article, and nesting parts now! Does that mean you've figured out nesting flows?

...no. But there's a [new experiment up](https://github.com/Zhuinden/Flow-Alpha-Master-Detail), though.

## ...then is what you've achieved really all that revolutionary?

Who knows! Someone called Jim Baca [had already attempted making a master-detail flow](https://www.reddit.com/r/androiddev/comments/48ft68/master_detail_with_squares_flow/) using Flow 1.0-alpha, but he [eventually ran into the strangest issues in his experiment](https://www.reddit.com/r/androiddev/comments/49clgn/go_with_the_flow_handling_configuration_changes/), and honestly, the "solution" he provided didn't really get upvotes on Reddit either - for a reason, really. What on earth is this?

``` java
    if (dest instanceof DefaultKey) {
        initialize();
        callback.onTraversalCompleted();
        return;
    } else if(shouldRun){
        initialize();
    }
```

Never seen anything like it.

As such, I've set out on a quest of my own to create a **real** master-detail flow, with the ability to create non-master-detail layouts as well, and preserve state properly! None of this "configuration change initialization hack magic" thing.

## Does that mean the resulting code in your case is perfectly stable and you've solved every problem you came across?

Nope! The current state has *one* limitation, and that's that you can't *directly* start a Detail. I couldn't make Flow add the master before it for some reason, as I'd have to modify the backstack during an active traversal, and it's just not working! It **should** but it doesn't. Weird stuff.

But if you only start fullscreen or master, and you start details only from masters, then it works fine.

(...and when you're navigating to a stray master with no details, then it doesn't automatically go back twice. I couldn't figure that out yet either, hence the *part 1* in the title.)

# Okay, I guess I'm listening. What's the magic?

Well, as you most likely know, what you get from Flow is a **list** of *keys* (pojos) that show you your current "context chain". It's like a flattened array of activities and fragments, right? 

So what you have to do is set up your views according to the current active state. 

    If it's fullscreen, set up fullscreen; 
    if it's master-detail, 
       then if portrait, set up single pane, 
       and if landscape, set up dual-pane master-detail. 

Funky times await!

## I don't like where this is going. This is going to be ugly and complicated, isn't it.

Yup! Here's the main `dispatcher` logic, also can be seen in [source](https://github.com/Zhuinden/Flow-Alpha-Master-Detail/blob/master/app/src/main/java/com/zhuinden/flow_alpha_master_detail/MainActivity.java#L97-L195).

``` java
    @Override
    public void dispatch(Traversal traversal, TraversalCallback callback) {
        History destination = traversal.destination;
        History origin = traversal.origin;
        if(origin != null && origin.top() != null && origin.top().equals(destination.top())) { //short circuit on same key
            callback.onTraversalCompleted();
            return;
        }

        Object destTop = destination.top();
        if(!(destTop instanceof IsFullScreen || destTop instanceof IsMaster || destTop instanceof IsDetail)) {
            throw new IllegalArgumentException("The destination [" + destTop + "] does not implement either of the mandatory marker interfaces.");
        }
        IsLayoutKey destKey = (IsLayoutKey) destTop;

        View previousView = root.getChildAt(0);
        if(previousView != null) {
            if(previousView instanceof SinglePaneContainer) {
                SinglePaneContainer singlePaneContainer = (SinglePaneContainer) previousView;
                if(singlePaneContainer.getChildAt(0) != null) {
                    persistViewToState(traversal, singlePaneContainer.getChildAt(0));
                }
            } else if(previousView instanceof MasterDetailContainer) {
                MasterDetailContainer masterDetailContainer = (MasterDetailContainer) previousView;
                RelativeLayout masterContainer = masterDetailContainer.getMasterContainer();
                RelativeLayout detailContainer = masterDetailContainer.getDetailContainer();
                if(destKey instanceof IsMaster || destKey instanceof IsFullScreen) {
                    persistViewToState(traversal, masterContainer.getChildAt(0));
                }
                if(destKey instanceof IsMaster || destKey instanceof IsFullScreen || destKey instanceof IsDetail) {
                    persistViewToState(traversal, detailContainer.getChildAt(0));
                }
            } else {
                persistViewToState(traversal, previousView);
            }
        }

        Context destContext = traversal.createContext(destKey, this);
        View destView = LayoutInflater.from(destContext).inflate(destKey.getLayout(), root, false);

        restoreViewFromState(traversal, destView);

        if(destKey instanceof IsFullScreen) {
            if(previousView != null) {
                root.removeView(previousView);
            }
            root.addView(destView);
            callback.onTraversalCompleted();
        } else {
            View currentContainer = root.getChildAt(0);
            if(!(currentContainer instanceof MasterDetailContainer || currentContainer instanceof SinglePaneContainer)) {
                if(currentContainer != null) {
                    root.removeView(currentContainer);
                }
                currentContainer = LayoutInflater.from(this).inflate(R.layout.layout_master_detail_container, root, false);
                root.addView(currentContainer);
            }

            if(currentContainer instanceof MasterDetailContainer) {
                MasterDetailContainer masterDetailContainer = (MasterDetailContainer) currentContainer;
                masterDetailContainer.getDetailContainer().removeAllViews();
                if(destKey instanceof IsMaster) {
                    masterDetailContainer.getMasterContainer().removeAllViews();
                    masterDetailContainer.getMasterContainer().addView(destView);
                } else if(destKey instanceof IsDetail) {
                    Iterator<IsLayoutKey> destinationHistory = destination.reverseIterator();
                    IsMaster currentMaster = null;
                    while(destinationHistory.hasNext()) {
                        IsLayoutKey iterHistory = destinationHistory.next();
                        if(iterHistory instanceof IsMaster) {
                            currentMaster = (IsMaster) iterHistory;
                        }
                    }
                    if(currentMaster == null) { //TODO: ensure that adding a detail without previous master will still open master!
//                      Flow flow = Flow.get(getBaseContext());
//                      flow.replaceTop(((IsDetail) destKey).getMaster(), Direction.FORWARD);
//                      flow.set(destKey);
//                      return;
                        throw new IllegalStateException("Cannot open directly without adding its master [" + ((IsDetail) destKey).getMaster() + " first!");
                    }
                    View currentMasterView = masterDetailContainer.getMasterContainer().getChildAt(0);
                    if(currentMasterView == null) {
                        Context masterContext = traversal.createContext(currentMaster, this);
                        View masterView = LayoutInflater.from(masterContext)
                                .inflate(currentMaster.getLayout(), masterDetailContainer.getMasterContainer(), false);
                        restoreViewFromState(traversal, masterView);
                        masterDetailContainer.getMasterContainer().addView(masterView);
                    }
                    masterDetailContainer.getDetailContainer().removeAllViews();
                    masterDetailContainer.getDetailContainer().addView(destView);
                }
            } else if(currentContainer instanceof SinglePaneContainer) {
                SinglePaneContainer singlePaneContainer = (SinglePaneContainer)currentContainer;
                singlePaneContainer.removeAllViews();
                singlePaneContainer.addView(destView);
            }
            callback.onTraversalCompleted();
        }
    }
```

Which is using the following two methods:

``` java
    protected void persistViewToState(Traversal traversal, View view) {
        if(view != null) {
            State outgoingState = traversal.getState(Flow.getKey(view.getContext()));
            if(outgoingState != null) {
                Log.i(TAG, "Persisting outgoing state for [" + view + "]");
                outgoingState.save(view);
                if(view instanceof Bundleable) {
                    Log.i(TAG, "Persisting state to bundle for " + view);
                    outgoingState.setBundle(((Bundleable) view).toBundle());
                }
            }
        }
    }

    protected void restoreViewFromState(Traversal traversal, View view) {
        Log.i(TAG, "Restoring view state for [" + view + "]");
        State incomingState = traversal.getState(Flow.getKey(view.getContext()));
        if(incomingState != null) {
            incomingState.restore(view);
            if(view instanceof Bundleable) {
                Log.i(TAG, "Restoring state from bundle for [" + view + "]");
                ((Bundleable) view).fromBundle(incomingState.getBundle());
            }
        }
    }
```

## Oh god. What is that thing?

Exactly what I said previously, really. As usual, a `Flow.Dispatcher` does the following things:

1.) persist the state of the previous view, then remove it.

2.) create the context for the new key, from which the new view is made.

3.) restore view state to new view if exists

4.) add new view to container

### What's different here? This is clearly more complicated.

In this particular case, due to how the container itself can change depending on whether you're full-screen or master/detail, it slightly changes up a bit:

1.) persist the state of the previous view if it's a candidate for removal, then remove it.

2.) create the context for the new key, from which the new view is made.

3.) restore view state to new view if exists

4.) if the current container does not suit the type of key, then remove current container, and add the new container.

5.) using the new container, add the new view.

6.) if the new view is a detail and you're going backwards, then if you have a dual-pane, then you have to add the corresponding master as well to the left pane.

## ...is there anything else needed to make this work? I mean, it's ugly as it is. And you're not even animating yet!

Well, actually...

    java.lang.IllegalStateException: No services currently exists for key com.zhuinden.flow_alpha_master_detail.paths.SecondMasterKey@533c610c
    at flow.KeyManager.findServices(KeyManager.java:72)
    at flow.Traversal.createContext(Traversal.java:42)
    at com.zhuinden.flow_alpha_master_detail.MainActivity.dispatch(MainActivity.java:179)
    at flow.Flow$PendingTraversal.dispatch(Flow.java:351)
    at flow.Flow$3.doExecute(Flow.java:154)
    at flow.Flow$PendingTraversal.execute(Flow.java:359)
    at flow.Flow.move(Flow.java:250)
    at flow.Flow.setHistory(Flow.java:152)
    at flow.Flow.goBack(Flow.java:242)
    at com.zhuinden.flow_alpha_master_detail.MainActivity.onBackPressed(MainActivity.java:44)
    at android.app.Activity.onKeyUp(Activity.java:2145)

### What the hell is that?!

Okay, so, apparently in order to make the `Flow.Services` work properly as expected (yes, even if you're not using them), then if you have a `Key` that's additionally *also* displayed with **another** key, then you have to make the key (for example in this case, the `DetailKey`) into a `TreeKey`, and specify its parent.

``` java
    import flow.ClassKey;
    import flow.TreeKey;

    /**
     * Created by Zhuinden on 2016.04.16..
     */
    public abstract class DetailKey extends ClassKey implements IsDetail, TreeKey {
        @Override
        public Object getParentKey() { //had to add this
            return getMaster();
        }
    }
```

This way, your detail keys can be set up like this

``` java
    public class SecondDetailKey extends DetailKey implements Parcelable, IsDetail {
        public SecondDetailKey() {
        }
    
        /* PARCELABLE IMPLEMENTATION HERE */
    
        @Override
        public IsMaster getMaster() {
            return new SecondMasterKey();
        }
    
        @Override
        public int getLayout() {
            return R.layout.path_second_detail;
        }
    }
```

With their corresponding masters

``` java
    public class SecondMasterKey extends ClassKey implements Parcelable, IsMaster {
        public SecondMasterKey() {
        }
    
        /* PARCELABLE IMPLEMENTATION HERE */
    
        @Override
        public int getLayout() {
            return R.layout.path_second_master;
        }
    }
```

And if you want a full-screen one, you can always just make that instead.

``` java
    public class ThirdFullScreenKey extends ClassKey implements Parcelable, IsFullScreen {
        public ThirdFullScreenKey() {
        }

        /* PARCELABLE IMPLEMENTATION HERE */

        @Override
        public int getLayout() {
            return R.layout.path_third_fullscreen;
        }
    }
```

### So you say your state preservation works fine (it does!), but what about the `Bundle` parameters you mentioned before?

Oh, right, it's there, [using the `ForceBundler` just like last time](https://github.com/Zhuinden/Flow-Alpha-Master-Detail/blob/master/app/src/main/java/com/zhuinden/flow_alpha_master_detail/MainActivity.java#L197-212).

``` java
    @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        if(root != null) {
            View currentView = root.getChildAt(0);
            if(currentView instanceof MasterDetailContainer) {
                MasterDetailContainer masterDetailContainer = (MasterDetailContainer) currentView;
                ForceBundler.saveToBundle(this, masterDetailContainer.getMasterContainer().getChildAt(0), masterDetailContainer.getDetailContainer().getChildAt(0));
            } else if(currentView instanceof SinglePaneContainer) {
                SinglePaneContainer singlePaneContainer = (SinglePaneContainer)currentView;
                ForceBundler.saveToBundle(this, singlePaneContainer.getChildAt(0));
            } else {
                ForceBundler.saveToBundle(this, currentView);
            }
        }
    }
```

## ....soooo can I go back to fragments now?

No. We'll either figure out how to modify the backstack during an active traversal, or we'll start looking into Conductor.

The current source is available [here](https://github.com/Zhuinden/Flow-Alpha-Master-Detail).