# How to set up developement environment

## Pre-requisite

* Git Client
* Any kind of web server on your laptop (e.g. apache httpd)

## Checkout Sources

`$ git clone git://github.com/daumeditor/DaumEditor.git`

또는 

`$ git clone git://github.com/your_forked_repository/DaumEditor.git`


## Map the project directory on your server

e.g. `httpd.conf`
`Alias /DaumEditor <your_working_directory>`

## Test

웹브라우저에서 아래의 페이지를 열어 확인합니다.

### Test Case

e.g. `http://<yourhostname>/DaumEditor/test/testrunner.html`

### Sample

e.g. `http://<yourhostname>/DaumEditor/daumeditor/editor.html`


# Build & Packaging

## Pre-requisite

* [Apache Ant](http://ant.apache.org/)

## Build

`DaumEditor$ ant`

## Test

웹브라우저에서 아래의 페이지를 열어 확인합니다.

`http://<yourhostname>/DaumEditor/build/dist/editor.html`


# FAQ

### 꼭 웹서버를 설치해야하나요?
