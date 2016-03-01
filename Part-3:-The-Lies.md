# YOU LIED TO US

....okay, that's not *completely* true, the bugs I'm going to talk about here were fixed in MY project only AFTER I wrote the second part. Don't look at me like that.

## But you knew there was something iffy with the Mortar ViewPresenters the whole time, didn't you?!

Yep! Can't deny it, to be honest. I just wasn't sure how to fix it at the time.

# ...wild accusations aside, where'd you lie again?

In Part 2, I made a few claims that aren't exactly true regarding the simplicity of the Mortar ViewPresenters.

- that `onSave()` is only executed when the View exists, so you can directly call `getView().getWhatever()` and persist it, even if you call `takeView()` in `onAttachedToWindow()`. It's not true, because `onSave()` can be called even when the view doesn't exist, in case you rotate the screen quickly enough that `onFinishInflate()` is called, but `onAttachedToWindow()` is not. But it works fine if you use `takeView()` in `onFinishInflate()`.

- that `onLoad()` is only executed when the View exists, so you can directly call `getView().setWhatever()` to load it back. It's not true, because `onLoad()` can be called even when the view doesn't exist yet, specifically when the application's presenter state comes back directly from the Path's parcel constructor.

- that `onLoad()` is called only when actually necessary, as in after process deaths and configuration changes. This is not true, because it's also called on flow transition, and as a result can be called multiple times.

- that `onSave()` is called whenever necessary, as in before process deaths and configuration changes, and also flow transitions. This is not true, it's not called on flow transition, it's called on configuration changes and process death (essentially when the path is preserved into History through `onSaveInstanceState()`, which doesn't happen on flow transition).

### What are the implications of this?

You can end up in a really messed up state where you rotate the screen, `onSave()` persists your current state, you do a Flow transition forward and a Flow transition backward. Your MortarScope will preserve your ViewPresenter, but `onLoad()` will be called and your state will be recreated from `onSave()`'s snapshot, and not from the latest state.

So if you rotate -> navigate forward -> navigate backward, you're pretty much guaranteed to end up with a messed up view state, because `onSave()` and `onLoad()` are called inconsistently (`onSave()` doesn't persist your data when you navigate away, but `onLoad()` loads back from what `onSave()` saved out).

# Now my project is completely broken if I rotate the screen, do a Flow transition, and navigate back. What do I do now?

There's a very peculiar way of writing the connection between your presenter and view to make sure your states are preserved properly throughout flow transition, configuration change and process death.

The rules are the following:

- You must drop your custom view in your presenter ONLY in `presenter.onExitScope()`, and also in a presenter callback on `onDestroy()`.

.

    @Override
    protected void onExitScope() {
        super.onExitScope();
        if(hasView()) {
            dropView(getView());
        }
    }

    @Override
    public void onDestroy() {
        if(hasView()) {
            dropView(getView());
        }
    }

- You must take your view in `onFinishInflate()`.

.

    @Override
    protected void onFinishInflate() {
        super.onFinishInflate();
        if(!isInEditMode()) {
            CameraComponent cameraComponent = DaggerService.getComponent(getContext());
            cameraComponent.inject(this);
            cameraComponent.inject(cameraPresenter);
            ButterKnife.bind(this);

            setActiveCameraId(cameraPresenter.getActiveCameraId());
            setRotationAngle(cameraPresenter.getRotationAngle());
            setState(cameraPresenter.getState());
            cameraPresenter.takeView(this);
        }
    }

- You must mirror your view state into your presenter, and you must initialize your view's state from the presenter's copy before you call `takeView()`.

.

    public State getState() {
        return state;
    }

    public int getActiveCameraId() {
        return activeCameraId;
    }

    public int getRotationAngle() {
        return rotationAngle;
    }

    public void setActiveCameraId(int activeCameraId) {
        cameraPresenter.setActiveCameraId(activeCameraId);
        this.activeCameraId = activeCameraId;
    }

    public void setRotationAngle(int rotationAngle) {
        cameraPresenter.setRotationAngle(rotationAngle);
        this.rotationAngle = rotationAngle;
    }

    public void setState(State state) {
        cameraPresenter.setState(state);
        this.state = state;
    }

- You must ensure that your Presenter loads the state into the View only on first initialization.

.

    public class CameraPresenter
            extends ViewPresenter<CameraView>
            implements MainActivity.LifecycleListener {
        @Override
        protected void onSave(Bundle outState) {
            super.onSave(outState);
            outState.putInt("activeCameraId", getView().getActiveCameraId());
            outState.putInt("rotationAngle", getView().getRotationAngle());
            outState.putString("state", getView().getState().name());
        }

        private boolean didLoad;

        @Override
        protected void onLoad(Bundle savedInstanceState) {
            super.onLoad(savedInstanceState);
            if(savedInstanceState != null) {
                int activeCameraId = savedInstanceState.getInt("activeCameraId", -1);
                int rotationAngle = savedInstanceState.getInt("rotationAngle", 90);
                CameraView.State state = CameraView.State.valueOf(savedInstanceState.getString("state", CameraView.State.CAMERA_MODE.name()));
                if(!didLoad) {
                    this.activeCameraId = activeCameraId;
                    this.rotationAngle = rotationAngle;
                    this.state = state;
                    didLoad = true;
                }
            } else {
                didLoad = true;
            }
        }

        private int activeCameraId;
        private int rotationAngle;
        private CameraView.State state;

        public boolean isLoaded() {
            return didLoad;
        }

# Dafuq?

Well, that's what you have to do, otherwise your state persistence will be wrong. This way, you ensure that

- Your Presenter loads from the bundle only if it had to be loaded directly from the bundle, and only once

- Your View initializes its state properly from the Presenter retained in the MortarScope, and it initializes itself from the Bundle's state if the Presenter was recreated from scratch

- Your View is properly bound to the Presenter with `takeView()` and `dropView()`, and there is no case where `onSave()` doesn't have access to the View anymore.

- Your View is properly initialized, even when the Presenter's state is recreated from the Path's persisted Bundle, when the View does not exist yet.

### ...are you sure this is easier than `onSaveInstanceState()` and `onRestoreInstanceState()`?

No, but this is still a reliable backstack implementation. If you obey these rules, that is.

# Yep, you lied.

Sorry. But it works fine now!