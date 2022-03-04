## Why is remote code execution hard?
Well, the main problem in our project is executing code on the server. There are several problems when you try to implement it.
1. You can't just let any code run on your server. (Hackers)
2. How do you handle forever loops?
3. How can you fairly execute everyone's code with equal resources?
4. Too many languages to support
5. Network calls
6. Where to store the output?
7. What's the execution time?

## Solution
*Run the code in a container. Duh.*

But wait. Containers are too slow and if you install JVM every time you spin up a container, it's gonna take at least 5 minutes just to execute once.

## What's a better solution?
We decided to use https://github.com/engineer-man/piston.
He essentially uses some lightweight containers to do the same job and takes care of everything. And the best part? He made a docker image for the service. So all we need to do is pull his image and voila. And it's super-fast (< 1s).