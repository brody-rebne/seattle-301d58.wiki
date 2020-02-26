## The Call Stack

* A call stack is a metaphorical stack of functions, stacked in an order of dependencies
* Any new functions called by a function in the stack is added on top of the stack
* Functions will not move forward until their stacked dependencies complete
* Stacks can pile too high to be tracked, causing a stack overflow (.com)

For example:

```
function patDog(dog){
  sayHiDoggy(dog){
    human.say(`Hi ${dog}!`);
  }
  dog.pat();
  dog.patCount++;
}
```

Within the patDog() function, the sayHiDoggy() function must complete before the dog is patted and its pat count is incremented.

Once a call is completed, it is 'popped' off the stack and the next call resumes.