# You seem to be getting to this early. Are you that eager to explain the code?

Why, yes I am! In fact, I realize it's *not* weekend yet, but I was both too tired to code, but also too enthusiastic not to explain this thing.

# So... is it code time? Like, setting things up and why you do what you do?

Yep! Although I [already kinda did that once](https://github.com/Zhuinden/MortarFlowInitialDemo), it's never too late to refresh what we know. We pretty much need to analyze just what is required to get things ticking in the `CustomApplication` and `MainActivity` classes, considering that's where all the setup magic happens.

## CustomApplication

    public class CustomApplication extends Application {
        public static final String TAG = "CustomApplication";

        private MortarScope rootScope;
    
        public static CustomApplication get() { //i like accessing this class with `CustomApplication.get()`
            return ApplicationHolder.INSTANCE.getApplication();
        }
    
        @Override
        public void onCreate() {
            super.onCreate();
            ApplicationHolder.INSTANCE.setApplication(this);
            InjectorService.obtain().inject(this);
            Timber.plant(new Timber.DebugTree()); //timber is a logger library. You've probably heard of it.
        }
    
        @Override
        public Object getSystemService(String name) {
            //please note that on certain Samsung devices, this method is called BEFORE onCreate().
            if(rootScope == null) {
                rootScope = MortarScope.buildRootScope()
                        .withService(InjectorService.TAG, new InjectorService(this))
                        .build("Root");
            }
            if(rootScope.hasService(name)) { // if the additional "Context" service is within Mortar
                return rootScope.getService(name);
            }
            return super.getSystemService(name); // otherwise return application level context system service
        }
    }

This here sets up the ROOT scope for `Mortar`'s scoping mechanism. What's the scoping mechanism for? It allows you to create a storage mechanism that is preserved across configuration changes and is referred to based on the SCOPE TAG (which is merely a String). It's really similar in what it does to what [this guy did in his ComponentCacheDelegate](http://blog.bradcampbell.nz/mvp-presenters-that-survive-configuration-changes-part-2/), except it's hierarchical and uses `getSystemService()` to return all kinds of goodies.

### Wait a second... why are you redefining `getSystemService()`? I've seen it before (or I haven't, whatever) and it looks hella confusing. Why would you do that?

According to [a previous pull-request for Mortar](https://github.com/square/mortar/pull/70), previously Mortar used to use ContextWrappers called [MortarContext](https://github.com/holmes/mortar/commit/46dc6e19fa0dc5b52b861430b010a73ba22fdf2a) around the Activity Context, but the manual instantiation was more hacky and you had to cast it and it could mess things up as it had to be the "most outer context wrapper". And you've probably heard of ContextThemeWrappers and stuff, it just didn't play nice. 

(Makes you wonder why Flow-Path uses the [PathContext](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/flow/path/PathContext.java) ContextWrappers to keep the information that remembers the chain of paths to know which Mortar Scope is bound and which is not, right? It's actually one of the things seemingly removed in Flow 0.13-SNAPSHOT, but the thing is just not stabilized yet. It's just worth noting this particular change if we'll ever get past the API quake.)

### HOLD IT! There's one more thing there that you need to explain!

Yes, the `InjectorService`, glad you noticed! That's a wrapper around the `ApplicationComponent` of Dagger2, a `@Singleton` scoped component.

    public class InjectorService {
        public static final String TAG = "InjectorService";

        private ApplicationComponent applicationComponent; //dagger2 app level component

        InjectorService(CustomApplication customApplication) {
            AppContextModule appContextModule = new AppContextModule(customApplication);
            applicationComponent = DaggerApplicationComponent.builder()
                    .appContextModule(appContextModule)
                    .build();
        }

        public ApplicationComponent getInjector() { //return the app component to inject `this` with it
            return applicationComponent;
        }
    
        public static InjectorService get(Context context) {
            //this is needed otherwise the compiler is whining. -_-
            //noinspection ResourceType
            return (InjectorService) context.getSystemService(TAG);
        }
    
        public static ApplicationComponent obtain() {
            return ((InjectorService) MortarScope.getScope(CustomApplication.get()).getService(TAG)).getInjector();
        }
    }

Honestly, I'm not even sure what `InjectorService.get(context)` is for at this point, when you can just `obtain()` it directly from the static application instance. This is required because we're using subscoped components for the view-scoped dependencies. That's really all you need - the component, statically accessible anywhere, from the Root mortar scope, when needed. Neat!

That really is all there is to know about it, though.

## MainActivity

This one gets a bit confusing because it sets up the `FlowDelegate` along with the `ActivityScope`, but it also sets up Mortar's `BundleServiceRunner` as a "service" within the activity scope. And it sets up the main activity's `PathContainer` too to show some paths managed by Flow. That's a lot of things!

    public class MainActivity
        extends AppCompatActivity
        implements Flow.Dispatcher {

        private static final String TAG = "MainActivity";

        protected BasePath currentPath;

        protected HandlesBack handlesBack;

        private FlowDelegate flowSupport;

        protected MortarScope activityScope;

        private RelativeLayout rootContainer;

        @Bind(R.id.progress)
        ProgressWheel progressWheel;

        @Bind(R.id.overlay)
        RelativeLayout overlay;

        @Bind(R.id.main_path_container)
        MortarScreenSwitcherFrame framePathContainerView;

        @Bind(R.id.toolbar)
        Toolbar toolbar;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            //EVENTBUS INIT
            SingletonBus.INSTANCE.register(this);

            //MORTAR INIT
            MortarScope parentScope = MortarScope.getScope(getApplication());

            activityScope = parentScope.findChild(TAG);
            if(activityScope == null) {
                activityScope = parentScope.buildChild()
                                    .withService(BundleServiceRunner.SERVICE_NAME, new BundleServiceRunner())
                                    .build(TAG);
            }
            InjectorService.obtain().inject(this); // MORTAR + DAGGER

            //FLOW PATH INIT 
            // ( https://github.com/square/flow/issues/90 because of https://github.com/square/mortar/issues/145 )
            PathContext pathContext = PathContext.root(this);
            rootContainer = (RelativeLayout) LayoutInflater.from(this).cloneInContext(pathContext).inflate(R.layout.activity_main, null); 
            setContentView(rootContainer);
            ButterKnife.bind(this);
    
            // VIEWS INIT
            setSupportActionBar(toolbar);
            if(getSupportActionBar() != null) {
                getSupportActionBar().setDisplayShowTitleEnabled(false);
                getSupportActionBar().setDisplayShowHomeEnabled(false);
                //getSupportActionBar().setHomeAsUpIndicator(R.drawable.ic_menu);
            }
            toolbar.setContentInsetsAbsolute(0, 0);
    
            //FLOW INIT
            StateParceler parceler = new ParcelableParceler();
            FlowDelegate.NonConfigurationInstance nonConfig = (FlowDelegate.NonConfigurationInstance) getLastCustomNonConfigurationInstance();
            handlesBack = (HandlesBack) framePathContainerView;
    
            flowSupport = FlowDelegate.onCreate(nonConfig,
                    getIntent(),
                    savedInstanceState,
                    parceler,
                    History.emptyBuilder().push(new HelloPath()).build(),
                    this);
    
            BundleServiceRunner.getBundleServiceRunner(this).onCreate(savedInstanceState); // MORTAR
        }
    
        @Override
        protected void onSaveInstanceState(Bundle outState) {
            super.onSaveInstanceState(outState);
            flowSupport.onSaveInstanceState(outState); //FLOW
            BundleServiceRunner.getBundleServiceRunner(this).onSaveInstanceState(outState); // MORTAR
        }
    
        @Override
        public Object onRetainCustomNonConfigurationInstance() {
            return flowSupport.onRetainNonConfigurationInstance(); // FLOW
        }
    
        @Override
        protected void onPause() {
            flowSupport.onPause(); // FLOW
            SingletonBus.INSTANCE.setPaused(true);
            super.onPause();
        }
    
        @Override
        protected void onResume() {
            super.onResume();
            flowSupport.onResume(); // FLOW
        }
    
        @Override
        protected void onPostResume() {
            super.onPostResume();
            SingletonBus.INSTANCE.setPaused(false);
        }
    
        @Override
        protected void onNewIntent(Intent intent) {
            super.onNewIntent(intent);
            flowSupport.onNewIntent(intent); // FLOW
        }
    
        @Override
        protected void onDestroy() {
            ButterKnife.unbind(this);
            SingletonBus.INSTANCE.unregister(this);
            // activityScope may be null in case isWrongInstance() returned true in onCreate()
            if(isFinishing() && activityScope != null) {
                activityScope.destroy();
                activityScope = null;
            }
            super.onDestroy();
        }
    
        @Override
        public Object getSystemService(String name) {
            // MORTAR
            if(activityScope != null && activityScope.hasService(name)) {
                return activityScope.getService(name);
            }
    
            //FLOW
            if(flowSupport != null) {
                Object flowService = flowSupport.getSystemService(name);
                if(flowService != null) {
                    return flowService;
                }
            }
    
            //DEFAULT
            return super.getSystemService(name);
        }
    
        @Override
        public void onBackPressed() {
            if(currentPath.onBackPressed()) {
                return;
            }
    
            if(getOverlay().getVisibility() != View.VISIBLE) {
                if(handlesBack.onBackPressed()) {
                    return;
                }
                if(flowSupport.onBackPressed()) {
                    return;
                }
                super.onBackPressed();
            }
        }
    
        public RelativeLayout getOverlay() {
            return overlay;
        }
    
        @Override
        public void dispatch(final Flow.Traversal traversal, final Flow.TraversalCallback callback) {
            for(Object objectPath : traversal.origin) {
                BasePath basePath = (BasePath) objectPath;
                basePath.unbindActivity();
            }
            for(Object objectPath : traversal.destination) {
                BasePath basePath = (BasePath) objectPath;
                basePath.bindActivity(this);
            }
            currentPath = traversal.destination.top();
    
            //boolean canGoBack = traversal.destination.size() > 1;
            //actionBar.setDisplayHomeAsUpEnabled(canGoBack);
            //actionBar.setHomeButtonEnabled(canGoBack);
            framePathContainerView.dispatch(traversal, new Flow.TraversalCallback() {
                @Override
                public void onTraversalCompleted() {
                    invalidateOptionsMenu();
                    callback.onTraversalCompleted();
                }
            });
        }

        public static class DummyEvent { // exception if subscribed with no event:
        }                                // https://github.com/greenrobot/EventBus/issues/58

        public void onEventMainThread(DummyEvent dummyEvent) {
        }
    }

So, what do we see here?

* Initializing the FlowDelegate with the default history, the state parceler (which creates a history entry from the path, in this case it's purely parcelable so that you can add the presenter state bundle to it), and other similar things. Also calling its methods to check for given lifecycle callbacks. (Note: in 0.13-SNAPSHOT, the FlowDelegate was replaced with a retained fragment called [InternalLifecycleIntegration](https://github.com/square/flow/blob/master/flow/src/main/java/flow/InternalLifecycleIntegration.java) bound to `ApplicationLifecycleCallback`.)
* Initializing the Activity-level Mortar Scope, and adding the `BundleServiceRunner` as a service.
* Setting up the Path Container, while also avoiding the referred issues from Github with AppCompatActivity.
* Using the activity as the main `Flow.Dispatcher` which delegates this call to the PathContainerView that can show custom views associated with a path, and handle their transitions.
* EventBus because why not.

In case you're intrigued, the `Flow.Traversal` object stores every path in the path chain of the previous state in `origin`, and every path in the path chain of the new state in `destination`. So if you step backwards, you'd go from `[Hello, World]` to `[Hello]`. If you set an object that equals another Path in the states, it does CLEAR_TOP and jumps to that given state. For example, if in `World`, you do `Flow.get(getContext()).set(new HelloPath());`, you'd to back to `[Hello]`.

## This really is just the boring setting up part, isn't it...?

Yup! You are correct! The **REAL** setup part is the paths!

# Path setup

I've already mentioned this in the previous part, but in my setup, there are 5 classes associated with a Path.

## The Path itself

That seems obvious, but it needs to be said. The PATH is a Parcelable object that represents the state. The Path is also mapped into a PathContext (by the ScreenScoper) like any Mortar service, and that PathContext is bound into the Custom View's context parameter. This way, any parameter provided to the Path in its constructor (and saved into the `dest` Bundle in `writeToParcel(Parcel dest)` method) can be easily acquired through for example `HelloPath helloPath = Path.get(getContext());` from within the custom view.

...wait a second, that's *not* obvious at all!

Indeed, the PATH functions as an "Intent" to set your Flow to a given State, therefore you ought to send it parameters from time to time. You *can* do that, and you *can* access your Path from your Custom View. It's safer to access it in your View, than it is to access it from your Presenter through the View; as `getView()` is nullable.

The Path in my setup extends [BasePath](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/flow/custom_path/BasePath.java), which was the result of me wanting to throw out the `@Layout` annotation as it made `SimplePathContainer` [really difficult to read with its annotation caching](https://github.com/square/mortar/blob/master/mortar-sample/src/main/java/com/example/mortar/screen/SimplePathContainer.java#L99-L113).  The BasePath specifies the **UNIQUE** scope tag (which tends to be the name of the class, and the path's parameters appended to it), the Layout that's inflated (a layout that contains the Custom Viewgroup at its root), and it allows you to communicate to the presenter and stores the presenter's state in the Flow history stack.

In the end, that was... not obvious.

## Associated Custom View Group

The heart and soul of the application is now not Activities, but Custom Viewgroups.

What you do is define your XML, know what your Root view group needs to be in that XML, then extend that view group. Then specify this new extended root in your XML.

    <?xml version="1.0" encoding="utf-8"?>
    <hu.zhu.example.mortarflowsetup.paths.hello.HelloView
        xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:paddingLeft="@dimen/activity_horizontal_margin"
        android:paddingRight="@dimen/activity_horizontal_margin"
        android:paddingTop="@dimen/activity_vertical_margin"
        android:paddingBottom="@dimen/activity_vertical_margin">

        <TextView
            android:text="Hello..." <!-- yes, use @string/. -->
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"/>
    
        <Button
            android:id="@+id/hello_go_to_next_screen"
            android:layout_centerInParent="true"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Go to next screen"/> <!-- yes, use @string/. -->
    </hu.zhu.example.mortarflowsetup.paths.hello.HelloView>

The ROOT is `HelloView`, and `HelloView` is a `RelativeLayout`. Now that you've extended it and inflating it only from an XML that defines these children, you can use `ButterKnife` (`findViewById()`) to obtain the view `R.id.hello_go_to_next_screen` reliably.

## Presenter

The `ViewPresenter<V extends View>` is primarily responsible for establishing a connection from the path to the view if needed, and also is responsible for the state persistence into a `Bundle` instead of a `BaseSavedState`.

    @Override
    protected void onSave(Bundle outState) {
        super.onSave(outState);
        Timber.v("onSave() called");
    }

    @Override
    protected void onLoad(Bundle savedInstanceState) {
        super.onLoad(savedInstanceState);
        Timber.v("onLoad() called");
        if(savedInstanceState != null) {
            if(getView() != null) {
                Timber.i("The view of this presenter exists, so you can load the state.");
            } else {
                //actually, this never happens. Just make sure you bind the views before calling `takeView(this)`.

                //actually, the above statement is a lie, and you should read Part 3 about this.
            }
        }
    }

It also has an `onEnterScope()` method. The order of execution is the following.

    <!-- created -->
    V/WorldPresenter﹕ onEnterScope() called
    V/WorldPresenter﹕ onLoad() called <!-- saveInstanceState is null -->
    V/WorldPresenter﹕ takeView() called
    <!-- ROTATION -->
    V/WorldPresenter﹕ onSave() called
    V/WorldPresenter﹕ dropView() called
    V/WorldPresenter﹕ onLoad() called
    V/WorldPresenter﹕ The view of this presenter exists.
    V/WorldPresenter﹕ takeView() called
    <!-- ROTATION END -->
    <!-- BACK PRESS -->
    V/WorldPresenter﹕ dropView() called
    V/WorldPresenter﹕ onExitScope() called
    <!-- destroyed -->

## Module / Component

Simple Dagger2 module and component that has a scoped provider which would retain the presenter for any inject call; especially considering that the component is bound into a Mortar scope with the help of the ScreenScoper. Which means it survives configuration change, while its state also survives process death within the History stack (as the Path serializes it out).

    @Module
    public class HelloModule {
        @Provides
        @ViewScope
        public HelloPresenter helloPresenter() {
            return new HelloPresenter();
        }
    }

    @Component(dependencies = {ApplicationComponent.class}, modules = HelloModule.class)
    @ViewScope
    public interface HelloComponent { //did I forget to extend from ApplicationComponent...?
        HelloPresenter helloPresenter();
    
        void inject(HelloView helloView);
        void inject(HelloPresenter helloPresenter);
        void inject(HelloPath helloPath);
    }

## That's.... a lot of code. Does it get better?

Well the Path being purely Parcelable bugs me, but you have to save out the Bundle given to you by the Mortar ViewPresenter somehow. Nobody likes creating CREATORs. There are probably APT-based libraries that can help a bit with that that I haven't started using yet. Honestly, [Mortar-Architect](https://github.com/lukaspili/Mortar-architect) is quite promising and kills boilerplate with APT, but its navigation seemed iffy to me.

### So... no?

...the transitions are way faster than ever before and the app is much faster now. It's well worth the price!

Also, I really need to do some `<T>` bindings here and there and then I could easily hide the code in generics and inheritance, but this is the current setup. Maybe later.

### So... I guess not yet. But at least we're done, then.

Well, not entirely. Not everything is explained yet.

### Huh? Didn't we set it up? It works!

Yes we did! But we have a bunch of stuff merged from the samples, samples that have since been removed. They clearly need an explanation, the `ScreenScoper` was rewritten, after all. And people don't know about the `MortarScreenSwitcherFrame` and there's definitely no way people understand the `SimplePathContainer`. And they have no idea about the `tag switcher key` in the `ids.xml`, either.

## Oh... You're right. I guess that does need an explanation.

But **Part 3** is the right place for that.

## Wait, you need to answer [the questions from Reddit](https://www.reddit.com/r/androiddev/comments/45vpbt/abandoning_the_activity_stack_using_flow_012_and/) first!

Ah yes. Mostly the PopupPresenter. [rjrjr wanted to kill that for a while now,](https://github.com/square/mortar/issues/102) but it's even more interesting that they [never really wanted it in in the first place, so I don't trust it much.](https://github.com/square/mortar/issues/55). The answer is [there](https://www.reddit.com/r/androiddev/comments/45vpbt/abandoning_the_activity_stack_using_flow_012_and/d00oglw), but is it the right one...?

As for stability, the setup I shared here seems to be working quite fine against process death and config changes; although I can't really say anything for the truly low-budget Chinese phones where not even the ANR Service is implemented. Who knows what works or doesn't on those things.

I mean, this is not related, but has anyone ever seen a stack trace like this one?

    Fatal Exception: java.lang.NoClassDefFoundError
    android.app.ANRManagerProxy
    android.app.ANRManagerNative.asInterface (ANRManagerNative.java:30)
    android.app.ANRManagerNative$1.create (ANRManagerNative.java:94)
    dalvik.system.NativeStart.run (NativeStart.java)

On an "ALPS H9503". Google it. You will barely find anything. It's not related to Flow nor Mortar, though.