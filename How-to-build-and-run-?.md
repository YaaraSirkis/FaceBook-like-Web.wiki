## Getting Started
First we will build and run the TCP serve. 
Second, we will build and run the API server.

- **When running the server, if the MongoDB is empty, it will insert automatically the default posts and users. If there is any problem, you can find the posts.json, and users.json on ./server**

Then we will build and run the Android and the Web FooBar application.  

# Build and run the TCP server

### Installation

Clone the repository and checkout to branch 'part 4' : 
```bash
git clone https://github.com/Shahar2612/Project-Part-1.git
```
Then, build the program
```bash
cmake -B build -S .
cmake --build build 
```
### Executing The Program 

Then, run the program.
```bash
./build/run_project
```

### With Docker:
build the program-
```bash
sudo docker build -t run_project .
```
execute the program-
```bash
sudo docker run -i -t -p 5555:5555 run_project
```

# Build and run the API server

### Dependencies

This project requires the following dependencies:

* [Node.js](https://nodejs.org/en/) - JavaScript runtime environment
* [npm](https://www.npmjs.com/) - Package manager for JavaScript
* [React](https://reactjs.org/) - JavaScript library for building user interfaces
* [MongoDB](https://www.mongodb.com/) - NoSQL database

### Installation

Clone the repository and checkout to branch 'part 4': 
```bash
git clone https://github.com/Shahar2612/ProjectPart2-Web.git
```

Download the necessary dependencies for both the web-client and the server separately.
first navigate to the web-client by writing 'cd web-client' and run the commend below. Then open a new terminal and navigate to the server by writing 'cd server' and run the commend below.

```
npm i --force
```
### Executing The Program - web

To run the Program, navigate to the server directory, and run the following command:

```bash
npm start
```

if you are using mac, run the following command:

```bash
npm run yaara
```

then open [http://localhost:8080](http://localhost:8080) 
to view it in your browser.

### Executing The Program - Android


To run the android client, open the android studio app on the android client folder. make sure that your android sdk has a correct config, and run it from there (of course you can run it both on an emulator, a phisycal device).
