The goal here was to implement a way of storing the user's SAS token between sessions. The simplest way of doing this is to store the token in a cookie that will contain the token, an expiration date that lines up with the token's expiration, and any other pertinent information.

As a demonstration, a few Javascript methods were written in Vue under the branch vueCookie. This example demonstrates writing a cookie, retrieving the information that was written, and deleting it.

Currently all values stored in the cookie are hard-coded. However, the methods are setup to take in parameters and should be easily adaptable once there is more information on what needs to be stored.