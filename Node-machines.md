# How to get started with Node machines
[Guide to Node Machines](https://docs.google.com/document/d/15zAkvL-tM-Ne0GChuTKEKZ9maDd7ENyY2w5jOPjD7sg/edit)

# How to get started with Node machines

### This document will briefly explain how to turn your API into a node machine pack. It will include steps like registering for npm(to upload packs) and how to connect which inputs to where in order to get a correct response out of your node machine.

## What is a node machine?
Node machines is a standardisation of how to build a simple request function, every node machine is just one function and every machinepacks is a collection of node machines. Therefore your API will be a machinepack where every function you have is a node machine(those that communicates with external sources, like twitter). Why is this a thing? Why do we want these node machines? The answers lies in that they are easy to use once you get the handle of one of them and they are easily reusable in other projects. 

Check this twitter node machines and test it out to get a feel for node machines: http://node-machine.org/machinepack-twitter/search-tweets

## How to build one
First thing first, start by installing the following three packages:
- yo
- generator-machinepack
- machinepack
These 3 packages will set up the machinepack up for you and the only thing you need to do is add node machines as .js files. 
Follow the getting started tutorial at: http://node-machine.org/implementing/Getting-Started

Once up and running you can start developing your own node machine.
Please read the following page to get a feel for what you’re going to create: 
http://node-machine.org/implementing/Your-First-Machine

Please note: it is recommended to structure the JSON request generally as laid out in the function in the “Your First Machine” page but this JSON request can be structured any way you like, e.g. you could use the twitter package to make a request to twitter instead of using the more general one like on the page. 

Note: Please be very careful that you put in the right outputs, the examples will tell the receiver what to expect from the node machine, if the output is different from what was expected the output will be null or undefined.  
E.g. if you have listed an output(in the success part of the exits) in the form of:
[{ “id”: 1234, “name”: “Ludwig”, “age”: 22}]
but instead it outputs:
[{“liuID”: “ludth908”, “name”:”Ludwig”, “age”:22}]
the output will be undefined or null for the receiver. It needs to be matched exactly as laid out in the example for it to give a correct output.

## Publishing your machinepack
When you’re satisfied with your node machines follow the end of: http://node-machine.org/implementing/Getting-Started

Note: you can also enter “npm version minor” to not do a fully new major version every time you make a change in your machinepack.
Note: You need to do a “npm login” before you can actually do “npm publish” otherwise you’ll get an error.

## Tips
I advise you to first test out and develop your API:s fully locally in API files as we have done during the pre-sprint phase. This is because it is very tedious and time consuming to constantly publish and download your machinepacks to test them out and it will waste a lot of time. Therefore it’s only when you’re fully satisfied with how your API works that it’s time to convert it into a machinepack.
