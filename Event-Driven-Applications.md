## Read

  * [Node Event Emitters Explained](https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a)
    * synch call to event
```
const EventEmitter = require('events');
class MyEmitter extends EventEmitter {}
const myEmitter = new MyEmitter();
myEmitter.on('event', function(a, b) {
  console.log(a, b, this);
  // Prints:
  //   Technoetics Club MyEmitter {
  //     domain: null,
  //     _events: { event: [Function] },
  //     _eventsCount: 1,
  //     _maxListeners: undefined }
});
myEmitter.emit('event','Technoetics', 'Club');
```
    * async call 
```
const EventEmitter = require('events');
class MyEmitter extends EventEmitter {}
const myEmitter = new MyEmitter();
myEmitter.on('event', function(a, b) {
  setImmediate(() => {
    console.log('this happens asynchronously');
  });
  function cb(){
    console.log('processed in next iteration',a,b);
  }
  process.nextTick(cb)
  console.log('processed in first iteration',a,b);
});
myEmitter.emit('event', 'Technoetics', 'Club');/**
 * Output of the above Program:
 * processed in first iteration Technoetics Club
 * processed in next iteration Technoetics Club
 * this happens asynchronously
 */
```
  * [Event Driven Programming](https://alligator.io/nodejs/event-driven-programming/)
    * definition: 
      * Event-Driven Programming is a logical pattern that we can choose to confine our programming within to avoid issues of complexity and collision. In this article we’re going to go over how Event-Driven Programming works and how we can make the best use of it in our Node.js projects.
    * note
      * EventEmitter2 and EventEmitter3 which promise a faster performance than the native EventEmitter.
## Bookmark

  * [Node Event Emitter](https://www.tutorialspoint.com/nodejs/nodejs_event_emitter.htm)
  * [Node docs: events](https://nodejs.org/api/events.html)
