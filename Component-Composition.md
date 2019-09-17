Read
  * [react basics recap](https://www.freecodecamp.org/news/these-are-the-concepts-you-should-know-in-react-js-after-you-learn-the-basics-ee1d2f4b8030/)
    * [fancy lifecycle image](http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)
    * 
  * [props.children](https://codeburst.io/a-quick-intro-to-reacts-props-children-cb3d2fce4891)
 ```javascript
const Picture = (props) => {
  return (
    <div>
      <img src={props.src}/>
      {props.children}
    </div>
  )
}
```
```javascript
//App.jsrender () {
  return (
    <div className='container'>
      <Picture key={picture.id} src={picture.src}>
          //what is placed here is passed as props.children  
      </Picture>
    </div>
  )
}
```
  * [browser router tutorial](https://blog.pshrmn.com/simple-react-router-v4-tutorial/)
    * this is all a lot to read on my own


Skim
  * [composition vs inheritance](https://reactjs.org/docs/composition-vs-inheritance.html)

Bookmark
  * [browser router api docs](https://reacttraining.com/react-router/web/api)
