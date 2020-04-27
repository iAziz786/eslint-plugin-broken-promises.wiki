When promises were introduced in the JavaScript world, working with asynchronous tasks was never been easier. But like many times, using a tool has certain tradeoffs and this eslint plugin helps you to avoid them as much as possible.

This is mainly motivated by the talk from [@jasnell](https://github.com/jasnell) on YouTube about the [broken-promises](https://www.youtube.com/watch?v=XV-u_Ow47s0)

### 1. Never resolve a promise in the same execution block as it was created