## Tweening

UI Animations are handled via a custom "WuiTween" system.
This is a custom tweening implementation built for Udon, with a maximum active tween count of 100.
WuiTween features require at least one "WuiTween" component existing in the scene.

The standard way of utilizing WuiTween is to use a WuiTweenAction component.
This gives a list of TweenActions that will be run either when the GameObject is enabled, or when "\_RunTween" is called on the backing WuiTweenActionUdon behaviour.

You can directly interface with WuiTween by calling different methods:

-   \_TweenPos: Tween a transform's position.
-   \_TweenPosX, Y, Z: Tween a transform's X, Y, or Z position.
-   \_TweenLocalPos: Tween a transform's local position.
-   \_TweenLocalPosX, Y, Z: Tween a transform's X, Y, or Z local position.
-   \_TweenRot: Tween a transform's rotation.
-   \_TweenLocalRot: Tween a transform's local rotation.
-   \_TweenScale: Tween a transform's scale, either via Vector3 or Float.
-   \_TweenColor: Tween an Image component's color.
-   \_TweenOpacity: Tween a CanvasGroup's opacity.
-   \_TweenWidth: Tween a LayoutElement's width.
-   \_TweenHeight: Tween a LayoutElement's height.
-   \_TweenAnchorPosition: Tween a RectTransform's Anchor Position.

Each of these return an index of the active tween task.
If -1 is returned, the tween was not started.

Since WuiTween doesn't apply a start value, a few extension methods have been provided for a transform:

-   SetPositionX, Y, Z: Set specifically one value in the position vector.
-   SetLocalPositionX, Y, Z: Set specifically one value in the local position vector.