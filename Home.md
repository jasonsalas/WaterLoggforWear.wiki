# Welcome to the WaterLogg for Wear 1.0 wiki!

### Codebase now stable
I've been jamming on the main feature set and UI elements, and it's now stable, so I've frozen the code for the v.1.0 release. That said, this is still a debug build, but you can clone the repo and build the app in Android Studio on your own and deploy it to your own devices. 

### OAuth credentials & HTTP requests 
This particular approach also uses the [Temboo Library for Fitbit](https://temboo.com/library/Library/Fitbit/), with the OAuth 1.0 credentials used by Fitbit and HTTP requests to the Fitbit API handled by Temboo. You could rebuild this using the more traditional approach and embed the authorization URL in a WebView on the handheld device to grant access to WaterLogg for Wear and handle the networking yourself, but I opted for the path of least resistance.

### Bug
There was an initial bug with the Message API not unlike that reported by [Philipp Adam on StackOverflow](http://stackoverflow.com/questions/26911367/android-wearablelistenerservice-has-to-be-called-twice-to-receive-message/27759639) that prevented the message from being sent from the wearable to the handheld, but it's been fixed by *increasing the connection timeout*.

I've got a lot more ideas about how to extend this service, while still keeping the goal of microinteractions in mind. I'd love to hear your feedback!

---

You can find out more wearable tips in my book, [Designing and Developing for Google Glass](http://www.amazon.com/Designing-Developing-Google-Glass-Differently/dp/1491946458), by O'Reilly & Associates. **Thanks for your support! :)**