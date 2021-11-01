To use Animated Router, you will need a react project. Use [Create React App](https://create-react-app.dev/) to create one.

Yarn
``` shell
yarn create react-app demo-app
cd ./demo-app
```
Npx
``` shell
npx create-react-app demo-app
cd ./demo-app
```

## Installation
Download the package using your favorite package manager.

Yarn
``` shell
yarn add animated-router-react
```
Npm
``` shell
npm install animated-router-react
```

## Basic Routing
Add the `Navigation` tag to your App component.
```JSX
import Navigation from 'animated-router-react';

function App() {
  return (
    <Navigation>
    </Navigation>
  );
}

export default App;
```
Next, add some Routes.

```JSX
import Navigation, { Route } from 'animated-router-react';
	
function App() {
  return (
    <Navigation>
      <Route
        path="/"
        component={<>Main</>}
      />
 					
      <Route
        path="/page1"
        component={<>Page 1</>}
      />
 					
      <Route
        path="/page2"
        component={<>Page 2</>}
      />
    </Navigation>
  );
}

export default App;
```
The `Route` component has two required properties.
1. The `path` is a property that defines your component address. For example, if you write `localhost:3000/page1` in your address bar, your browser displays page 1. The path should be a [valid URL path](https://www.w3.org/TR/2011/WD-html5-20110525/urls.html#valid-url). There are also two reserved paths: `/` and `/404`.
		
   * `/` means index route. This route will be displayed when you enter your page `localhost:3000/` without a specific path.
   * `/404` means page not found. This route is displayed if you try to open a page with a path that the `Navigation` component hasn't registered. For example: `localhost:3000/page3`.
		
2. The component property defines which page will be displayed. It can be any [JSX component](https://reactjs.org/docs/introducing-jsx.html), but if you want to animate your page during the transition, it must be a [React.forwardRef](https://reactjs.org/docs/forwarding-refs.html) component.

## Links

Ok, let’s add some links to your application.

```JSX
import Navigation, { Route, Link } from 'animated-router-react';
  
function App() {
  return (
     <Navigation>
       <Route
         path="/"
         component={(
           <>
             Main
             <Link to="/page1">Go to page 1</Link>
             <Link to="/page2">Go to page 2</Link>
           </>
         )}
       />
           
       <Route
         path="/page1"
         component={(
           <>
             Page 1
             <Link to="/1">Go to main page</Link>
             <Link to="/page2">Go to page 2</Link>
           </>
         )}
       />
           
       <Route
         path="/page2"
         component={(
           <>
             Page 2
             <Link to="/">Go to main page</Link>
             <Link to="/page1">Go to page 1</Link>
           </>
         )}
       />
    </Navigation>
  );
}

export default App;
```  
The `Link` component has one required property. It's `to`, that's defines where your browser redirects you if you click a link.
The link also has two optional properties: `className` and `style`. [You can use them to style your link](https://reactjs.org/docs/faq-styling.html). From CSS side Link is just an [
\<a\>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a) tag.

## Navigation bar
Links in our pages are very similar. So move it outside to simplify our code.

```JSX

import Navigation, { Route, Link } from 'animated-router-react';

function App() {
  return (
    <Navigation>
      <nav>
        <Link to="/">Go to main page</Link>
        <Link to="/page1">Go to page 1</Link>
        <Link to="/page2">Go to page 2</Link>
      </nav>

      <Route
        path="/"
        component={<>Main</>}
      />

      <Route
        path="/page1"
        component={<>Page 1</>}
      />

      <Route
        path="/page2"
        component={<>Page 2</>}
      />
   </Navigation>
  );
}

export default App;
```

If the `Router` finds [JSX](https://reactjs.org/docs/introducing-jsx.html) components that aren't `Route` type, it skips those components (React simply displays those components).

Ok, now let's add the footer in the same way.

```JSX
import Navigation, { Route, Link } from 'animated-router-react';
  
function App() {
  return (
   <Navigation>
      <nav>
        <Link to="/">Go to main page</Link>
        <Link to="/page1">Go to page 1</Link>
        <Link to="/page2">Go to page 2</Link>
      </nav>
      
      <Route
        path="/"
        component={<>Main</>}
      />
          
      <Route
        path="/page1"
        component={<>Page 1</>}
      />
          
      <Route
        path="/page2"
        component={<>Page 2</>}
      />
          
      <footer>© Someone 2077</footer>
   </Navigation>
 );
}

export default App;
```

## Styling

**WIP**