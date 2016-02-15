# What the Android Framework gives you

As you most likely know if you've stumbled here, the Android Framework gives you "Activity" to show your UI. In an Activity, you call `setContentView(R.layout.something)` to inflate a view/viewgroup hierarchy based on the specified layout XML that describes the root, and the views/viewgroups within.

What Activities also know is that as "Activity" contexts, they are allowed to ask the system to create other instances of Activities to show a different set of views, using Intents. Intents can be given parameters - primitives, serializables and parcelables.

The Activities that are left in the background might get destroyed by the system to reclaim resources, and are definitely destroyed and recreated in the case of configuration changes and then navigating back. As in; if you rotate your screen in Activity C, then you navigate back to Activity B, then your Activity B is recreated. The recreated Activity has access to its previous state from `onSaveInstanceState(Bundle)`, and accessing that Bundle in either `onCreate(Bundle)` or `onRestoreInstanceState(Bundle)` (which runs afterwards).

What's also worth noting is that your stack of Activities is preserved along with the Intents that were used to create them even during "Process Death", which means that when Android is low on memory, it mercilessly murders your application and recreated anew, but you start from the Activity that you put in background, and it reloads the state of the Activity like during any "configuration change" from the savedInstanceState Bundle.

## So what does it give you, again? TL;DR for me, please!

1. The Activity BACKSTACK that is persisted across configuration changes and process deaths (which Activity is on the screen, and which ones you came from previously).

2. The ability to provide PARAMETERS to the new Activity (Intent parameters, or Arguments bundle in case of Fragments), and these parameters being retained through configuration changes and process deaths.

3. A callback that allows you to SAVE and RESTORE your STATE in case your Activity is being reconstructed (configuration change, process death).

4. The PRESERVATION of VIEWSTATE of the views that are displayed in your Activity automatically along with your Activity state (the result of saveHierarchyState()).

5. The ability to specify ANIMATIONS between activities using `overridePendingTransition()`.

## What's the catch?
Not sure if you've noticed, but in some cases, the instantiation of Activities is... slow. Very slow. It's actually quite ridiculous if you have a splash screen up, you start the next activity, but before the next activity is shown, you get 3 seconds of wait for no real reason with the screen being black.

Sure, Fragments are faster, but then they give you weird IllegalStateExceptions every now and then (especially DialogFragments, ugh!)

# So what can you do?
Well, you can replace the whole system by turning your application into a Single-Activity setup, where: 

1. you use Custom Viewgroups in place of Activities, and have a backstack of these using Flow

2. you use Paths in place of Intents

3. you can use Mortar's ViewPresenters to use a state persistance bundle for your Custom Viewgroups

4. you can store the ViewState within your Paths (which are by default serialized into the History stack maintained by Flow)

5. you use View animations manually for the animation between your custom viewgroups.

## That's... interesting, I guess. So what are you doing, exactly?
As you probably figured out by now, the Mortar/Flow setup consists of 3+1 components.

* Flow: provides the activity backstack through the History stack. It's also responsible for serializing Paths to preserve the chain, along with the state preserved within the Path (normally just its parameters, but we'll also use this to store the presenter state in the history for surviving process deaths).

* Flow-Path: provides the context chain for which Custom Viewgroup still exists and which no longer exists. This is required to maintain which Mortar scope is meant to exist and which should be destroyed. It also handles saving the viewstate with the help of the Path Container, and paths also act as the new Intent mechanism as its parameters are serialized into the History stack.

* Mortar: provides the ability to persist Custom Viewgroup's state into Bundle instead of BaseSavedState, and also provides scopes that survive configuration changes.

* Dagger2: provides a Component that will provide a scoped instance of the presenter, then we will throw this Component into Mortar's scoping system to provide dependencies directly through the Path.

## Show code instead. You can't have an article without code!
Well, instead of the code, first I'll give you a warning.

_**This guide is about Flow 0.12 and Flow-Path 0.12. It is important to know that you mustn't directly use these libraries from the jcenter() or mavenCentral() repositories by this version, because Flow-Path contains a horrible breaking bug that I managed to figure out and fix. So if you use these libraries, use your own fork and apply the fix I specified in [this particular Github issue](https://github.com/square/flow/issues/116), or just use the version I bundled with [the code from my repository.](https://github.com/Zhuinden/MortarFlowSetup/tree/master/app/src/main/java)**_

By default, Flow-Path 0.12 has a bug, which is that if you navigate forward, your previous mortar scopes are destroyed, and only the current one is kept. This is due to a bug in how the elements() of the path's PathContext chain were not maintained whatsoever, and the PathContainer implementation I provide fixes that.

This means your presenter state was completely destroyed and your viewstate was lost just by navigating FORWARD. If you stepped backwards, your views had lost all state. Quite a breaking bug, no? Well, it's fixed now, so no worries, just make sure you use either the fix above, or the code from my repository. Speaking of which...

# Code. Now.
Okay, okay! The previous version of my setup [was here](https://github.com/Zhuinden/MortarFlowInitialDemo) and showed how to set up the activity but it's quite outdated, so the new version is [right here in my Github repository.](https://github.com/Zhuinden/MortarFlowSetup/).

### How does it work? 

Well, it's getting late and I'm not sure I can really stick around to explain that at the moment. Curses!

## You can't be serious. Explain.
Okay fine, I'll explain it really quickly!

* The [MainActivity](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/hu/zhu/example/mortarflowsetup/MainActivity.java) is responsible for the management and initial configuration of Flow, and the [CustomApplication](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/hu/zhu/example/mortarflowsetup/application/CustomApplication.java) along with [MainActivity](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/hu/zhu/example/mortarflowsetup/MainActivity.java) is responsible for the setup of Mortar to create the mortar scopes that can preserve Dagger components across configuration changes, thus not having to recreate your dependencies from scratch each time to rotate the screen.

* The [BasePath](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/flow/custom_path/BasePath.java) class is a Parcelable which is responsible for specifying the layout inflated by the [SimplePathContainer](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/flow/utils/SimplePathContainer.java), storing the state at which the application is currently in (which custom viewgroup is visible), and also has the view-scoped presenter injected within, thus allowing the Activity to communicate with the inflated view group through the presenter. This is important to store the Presenter State along with the Path's own parameters into the Flow History Stack. Please note that the [BasePath](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/flow/custom_path/BasePath.java) has a Mortar Scope associated with it created in the [ScreenScoper](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/mortar/utils/ScreenScoper.java), which is defined by the [TAG](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/flow/custom_path/BasePath.java#L27) that must be unique across Path instances within the History stack.

* [Each](https://github.com/Zhuinden/MortarFlowSetup/tree/master/app/src/main/java/hu/zhu/example/mortarflowsetup/paths) Path has 5 classes associated with them. The [Path](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/hu/zhu/example/mortarflowsetup/paths/hello/HelloPath.java) itself, the [Custom Viewgroup](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/hu/zhu/example/mortarflowsetup/paths/hello/HelloView.java) that contains the views, the [ViewPresenter](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/hu/zhu/example/mortarflowsetup/paths/hello/HelloPresenter.java) which can save the state of the Custom Viewgroup, a [Dagger2 module](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/hu/zhu/example/mortarflowsetup/paths/hello/HelloModule.java) that provides the view-scoped presenter instance, and the [Dagger2 component](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/hu/zhu/example/mortarflowsetup/paths/hello/HelloComponent.java) that creates the view-scoped presenter based on the module (and then the component is bound into the mortar scope associated with the path, thus preserving presenter state across configuration change). The Dagger2 component inherits all application-level dependencies.

* To change the views, you just need access to Flow (typically using the view's context), and then set the path manually

`    Flow.get(getContext()).set(new WorldPath());`

But if you need to clear the whole thing, you can just set a new History.

    Flow.get(flowSupport).setHistory(History.emptyBuilder()
                                        .push(new HelloPath())
                                        .build(), 
                                 Flow.Direction.FORWARD);

* The animation is provided in the [SimplePathContainer](https://github.com/Zhuinden/MortarFlowSetup/blob/master/app/src/main/java/flow/utils/SimplePathContainer.java) class, it was taken directly from Square's samples.

## Anything else you want to add...?
Yes, if you want to see a master-detail flow, you'll have to see the previously removed flow-sample made by Square, which luckily you can also [find on my Github page](https://github.com/Zhuinden/flow-sample/blob/master/src/main/java/com/example/flow/view/TabletMasterDetailRoot.java). I think it's interesting, albeit a bit confusing, that's for certain.

## When are you making the next part where you'll actually include more code?
Hopefully this weekend.

_If you feel like something is missing from this explanation, leave a comment here or on Reddit! I'll make sure it'll be part of the next article if I get to writing it._

_Article also present on [DZone](http://dzone.com/articles/android-abandoning-the-activity-stack-using-flowmo)_