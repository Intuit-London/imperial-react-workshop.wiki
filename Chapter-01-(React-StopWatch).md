## React Class and render it into UI 
1. Create empty Index.html in a folder say `chapter01`.
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Chapter 01</title>
  </head>
  <body>
  </body>
</head>
</html>
```
1. Download [React](https://unpkg.com/react@15/dist/react.js) and [React-Dom](https://unpkg.com/react-dom@15/dist/react-dom.js) libraries and add them to `lib` folder.
1. Include the libs to the index.html.
```html
<script src="../libs/react.js"></script>
<script src="../libs/react-dom.js"></script>    
```
1. Create a empty `div` with id as say `container`
```html
<h1>Chapter 01 - StopWatch using React</h1>
<div id="container">

</div>
```
1. Create React Component inside a script tag as follows
```javascript
    <script>
      var ExampleApplication = React.createClass({
        render: function() {
          var elapsed = Math.round(this.props.elapsed  / 100);
          var seconds = elapsed / 10 + (elapsed % 10 ? '' : '.0' );
          var message =
            'React has been successfully running for ' + seconds + ' seconds.';
          return React.DOM.p(null, message);
        }
      });
      // https://facebook.github.io/react/docs/top-level-api.html#react.createfactory
      var ExampleApplicationFactory = React.createFactory(ExampleApplication);
      var start = new Date().getTime();
      setInterval(function() {
        // https://facebook.github.io/react/docs/top-level-api.html#reactdom.render
        ReactDOM.render(
          ExampleApplicationFactory({elapsed: new Date().getTime() - start}),
          document.getElementById('container')
        );
      }, 100);
   </script>
```
1. Lets initialize this project with npm to help us install a `node` server. Run the command `npm init` in terminal under `chapter01`
   (accept all defaults)
1. Lets install a node http-server using the command `npm install --save http-server`.
1. Start node http-server using the command `node node_modules/http-server/bin/http-server`.
1. Open the link `http://localhost:8080/index.html` in say Chrome browser.

***
## Using JSX
1. Let's add in-browser babel transformer by adding a script tag
```javascript 
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.24/browser.min.js"></script> 
```
2. Edit the React class `ExampleApplication` script type to text/babel`.
```javascript 
<script type="text/babel">
```
```html
3. Edit the React class `ExampleApplication` to return the following instead of `React.DOM.p(null, message);`.
```html
return (<div>{message}</div>);
``` 

***

