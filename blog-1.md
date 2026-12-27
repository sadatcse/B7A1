# Title
Why any is a "Type Safety Hole" and Why unknown is Safer
## Introduction

When we start learning TypeScript, many beginner developer use any everywhere just to remove the red error lines. It feel very easy at first, but later it create big problem in real project. In this blog, I will talk about why any is called a "type safety hole", why unknown is a more safer option, and how type narrowing help us write safe code.


## Main Discussion

In TypeScript, any is called a "type safety hole" because it completely turn off type checking for a variable. When you use any, TypeScript stop warning you about mistakes—you can call any method or access any property even if it not exist, and the error will only show up when the app crash at runtime. On the other hand, unknown is the more safer choice for unpredictable data like API responses or user inputs because it force you to verify the type before using it. You cannot just call a string method on an unknown value without checking it first. This checking process is called type narrowing. By using checks like typeof, instanceof, or if conditions, you narrow down the variable's type to something specific (for example, confirming that an unknown value is actually a string), which let you work with it safely without losing TypeScript's protection.
function showMessage(input: unknown) {
  if (typeof input === "string") {
    // Ekhane TypeScript sure je input ekta string
    console.log(input.toUpperCase());
  } else {
    console.log("Not a string!");
  }
}

showMessage("hello bangladesh"); // HELLO BANGLADESH
showMessage(123);

## Conclusion

So, if you want to get the real benefit of TypeScript, try to avoid any as much as possible. Always prefer unknown when you don't know the exact data type, and use type narrowing before doing any operation. It might take few extra lines of code, but it will save you from many annoying runtime crash later.


