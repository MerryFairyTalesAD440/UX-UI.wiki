Investigated some of the basics around how to perform API calls in a web app developed in Angular. The HttpClient service is the primary method of doing this.

The HttpClient has all standard methods: post, get, put, and delete.

Angular also includes some tools for monitoring and logging the status of API calls, namely HttpRequest and HttpInterceptor.

HttpRequest can be used to create a better user experience for our application by providing a status on the progress of file transfers. Users of this app will be downloading books along with a number of audio files, which may take some time depending on their connection. It might be nice to give users some feedback on that.

HttpInterceptor can be used to log when the request was sent, when a response was received, and the outcome of the call. These might be useful features for troubleshooting.

More details on the HttpClient can be found in Angular's documentation: https://angular.io/guide/http

There is currently a demo of basic API functionality in Angular temporarily available here: https://angular-q3o3bc.stackblitz.io

One of the big challenges moving forward on this will be creating a more proper HttpClient service. Angular's documentation goes into this in detail. I spent some time working on this more robust implementation, but was unable to do so and had to fall back on this more simple demo instead. 