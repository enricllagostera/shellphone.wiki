<h2>VibeUtils</h2>


I based this vibration feedback tool in an [one-script solution posted by aVolpe](https://gist.github.com/aVolpe/707c8cf46b1bb8dfb363). I chose this solution for both its simplicity and the fact that it works with a majority of Android phones. However, it does not feature much control beyond duration of vibrations. I wanted to be able to get more nuance that on/off pulses, so I designed a small system for that. 

In VibeUtils, the difference of amplitude is simulated using short silence intervals to create a softer feel for the phone vibrations. Users can either define patterns manually or they can define curves of amplitude over time to create modulations. These can also me made to follow “live” the value of a variable.

<h3>[VibePlayer](https://github.com/enricllagostera/Shellphone/blob/master/Assets/Shellphone/VibeUtils/VibePlayer.cs)</h3>


This component handles combining the `CurvePlayer` requests for effects and the `PlayerConfig` information and sends it to the low-level `Vibration` class.

<h3>[VibrationFX](https://github.com/enricllagostera/Shellphone/blob/master/Assets/Shellphone/VibeUtils/VibrationFX.cs)</h3>


Users can create an instance of this ScriptableObject to manually define and fine-tune different patterns for low, mid and high amplitudes. These can be used directly by the `VibePlayer` component.

<h3>[CurvePlayer](https://github.com/enricllagostera/Shellphone/blob/master/Assets/Shellphone/VibeUtils/CurvePlayer.cs)</h3>


This `MonoBehaviour` can be added to a `GameObject` to play curve-based effects (`CurveFX` files).  It then refers to a `VibePlayer` component to actually play the vibrations.

<h3>[CurveFX](https://github.com/enricllagostera/Shellphone/blob/master/Assets/Shellphone/VibeUtils/CurveFX.cs)</h3>


This `ScriptableObject` stores a curve which is used to generate vibration patterns. By using the built-in `AnimationCurve` editor in the Inspector, users can visually design the intensity of vibration over time.

<h3>[PlayerConfig](https://github.com/enricllagostera/Shellphone/blob/master/Assets/Shellphone/VibeUtils/PlayerConfig.cs)</h3>


In this `ScriptableObject`, users can define a base duration for each vibration pattern, its minimal silence and vibration periods. It uses this information to construct a small vibration pattern, with a ratio of silence/vibration that most approximates a 0 to 1 ratio.

<h3>[Vibration](https://github.com/enricllagostera/Shellphone/blob/master/Assets/Shellphone/VibeUtils/Vibration.cs)</h3>


This is the class derived from [aVolpe](https://gist.github.com/aVolpe/707c8cf46b1bb8dfb363)’s script. It handles the low-level calls to the Android API.
