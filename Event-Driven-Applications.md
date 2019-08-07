## Read
  * [Node Event Emitters Explained](https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a)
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
```
const EventEmitter = require('events').EventEmitter;
const chatRoomEvents = new EventEmitter;

function userJoined(username){
  // Assuming we already have a function to alert all users.
  alertAllUsers('User ' + username + ' has joined the chat.');
}

// Run the userJoined function when a 'userJoined' event is triggered.
chatRoomEvents.on('userJoined', userJoined);
```

## Bookmark

  * [Node Event Emitter](https://www.tutorialspoint.com/nodejs/nodejs_event_emitter.htm)
    * wut
  * [Node docs: events](https://nodejs.org/api/events.html)
```
const EventEmitter = require('events');

class MyEmitter extends EventEmitter {}

const myEmitter = new MyEmitter();
myEmitter.on('event', () => {
  console.log('an event occurred!');
});
myEmitter.emit('event');
```