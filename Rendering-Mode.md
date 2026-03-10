# Since we're here now, you will be learning about how funkin' view handles rendering mode.

Similarly to how Plotagon Desktop Modded's Renderer is efficient with an nv12 shader from an external asset bundle, Funkin view's rendering mode is efficient with rgn565 because in no world would any fnf video not be of average quality.

Due to the apparent limitations, I will have no choice but to make an extern about it using opengl version specific functions. ES2: bufferSubData, and ES3: mapBufferRange. However, that's soon.