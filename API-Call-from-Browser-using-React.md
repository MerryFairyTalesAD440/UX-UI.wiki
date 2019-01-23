React JS is a component Javascript development that makes interactive UIs.  It uses components and encapsulates data and renders it to the web much quicker.  I created an simple application (see bottom) that uses API from Random User API, https://www.programmableweb.com/api/randomuser.  This call populated a list with a picture, sex, and the first and last name of the person and rendered to the website. I wasn't able to use Mikal's API but this JSON is almost the same as the book's. React has some great beginner tutorial and documentation on their [link](https://reactjs.org/).

Security wise, react is pretty good though it does have XSS Vulnerabilities according to some articles I read.  They do provide some tips on security such as serializing state on the server to be sent to the client.  Also, bad programming practice can lead to security vulnerabilities.

React implements a browser-independent DOM system for performance and cross-browser compatibility.  Should work on most browsers except for a few older versions of internet explorer.

Creating the code was a little tricky as with learning a new language.  There were a few bumps but after a few tries, I was able to get it work using Sublime.

Articles and sites for security:
https://medium.com/node-security/the-most-common-xss-vulnerability-in-react-js-applications-2bdffbcc1fa0
https://medium.com/dailyjs/exploiting-script-injection-flaws-in-reactjs-883fb1fe36c1

Pros and Cons of react:
https://www.altexsoft.com/blog/engineering/the-good-and-the-bad-of-reactjs-and-react-native/


Here an example code I created:



import React, { Component } from 'react';

class App extends Component {

  constructor(props) {
    super(props);
    this.state = {
      items: [],
    };
  }

  componentDidMount() {

    fetch('https://randomuser.me/api/?results=10')
    .then(results => {
        return results.json();
    }).then(data => {
        let items = data.results.map((pic) => {
            return(
                <div key={pic.results}>
                    <p><img src={pic.picture.thumbnail}/> {pic.gender} : {pic.name.first} {pic.name.last}</p>
                    </div>
                )
        })
        this.setState({items: items});
        console.log("state", this.state.items);
    })


  }

  render() {

        return (

    <div className="container2">
        <div className="container1">
            {this.state.items}
        </div>
    </div>

        );
    }
}

export default App;






