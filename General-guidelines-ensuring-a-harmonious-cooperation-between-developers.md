## Unity specific quirks
* In Unity, the role of the constructor is MOSTLY replaced by the Awake() function. As such, when initializing values, references etc. for a GameObject, do this inside the Awake() function, instead of in the constructor.
* Remember the [order of execution](https://docs.unity3d.com/uploads/Main/monobehaviour_flowchart.svg) in Unity. Consult this chart when in doubt or weird initialization bugs happen
* Physics calculations should happen inside the FixedUpdate() function; this function has the frequency of the physics system in Unity and as such all calculations done in here will be smooth, accurate and untied to the frame rate.
* Input from the player should be taken inside the Update() function; this ensures a snappy and smooth experience for the player.