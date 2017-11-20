# Installation

## Docker

TODO (see docker-compose.yml below)

## Docker Compose

An example docker-compose.yml file is located [here](https://github.com/maxibanki/golang-url-shortener/blob/master/docker-compose.yml).

## Prebuilt Binaries

Download the package for your architecture and operating system from [bintray](https://bintray.com/maxibanki/golang-url-shortener/travis-ci) and extract it. The tarball contains the binary and the default configuration file. To extract it execute the following command:

`tar -xjvf`

## Building from Source

Requirements:

- Node.js
- Yarn
- Make
- Golang 1.9+ with correctly set `GOPATH` and `GOPATH/bin` to the `PATH` environment variable

Start by getting the repository:

`go get -d github.com/maxibanki/golang-url-shortener`

You can ignore the 'no buildable Go source files in' warning. That just means that the compiler can't find the not yet static built frontend and template files. Next go into the downloaded folder.

`cd $GOPATH/src/github.com/maxibanki/golang-url-shortener`

Now we can execute our [Makefile](https://github.com/maxibanki/golang-url-shortener/blob/master/Makefile) which builds the binaries from source. To see the build steps, you can take a look at it.

`make`