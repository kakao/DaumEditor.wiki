## How to set up developement environment

1. Pre-requisite
    * Git Client
    * Any kind of web server on your laptop (e.g. httpd)

1. Checkout Sources
```bash
$ git clone git://github.com/daumeditor/DaumEditor.git
or 
$ git clone git://github.com/<your_forked_repository>/DaumEditor.git
```

1. Map the working copy directory on your server
```apache
# `httpd.conf`
Alias /DaumEditor <your_working_directory>
```

1. Open the following pages on your web browser.
    * Test Case : `http://<yourhostname>/DaumEditor/test/testrunner.html`
    * Sample : `http://<yourhostname>/DaumEditor/daumeditor/editor.html`



## Build & Packaging

1. Pre-requisite

* [Apache Ant](http://ant.apache.org/)

1. Build

`DaumEditor$ ant`

1. Test

웹브라우저에서 아래의 페이지를 열어 확인합니다.

`http://<yourhostname>/DaumEditor/build/dist/editor.html`


# FAQ

### 꼭 웹서버를 설치해야하나요?
