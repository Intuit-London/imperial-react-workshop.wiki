### React Class and render it into UI 
1. Create empty Index.html.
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
```
1. Download React and React-Dom libraries and add them to lib folder.
1. Include the libs to the index.html.
1. Create React Component as follows
```javascript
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
```
1. Links
https://facebook.github.io/react/docs/top-level-api.html#reactdom.render
https://facebook.github.io/react/docs/top-level-api.html#react.createfactory

***
### Use JSX
