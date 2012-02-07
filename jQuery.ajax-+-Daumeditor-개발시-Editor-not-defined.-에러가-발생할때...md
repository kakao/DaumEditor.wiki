jQuery로 개발을 하던중에 PIMS 부분에서 에디터를 붙여보고 싶다는 생각에 
이곳에서 다운받은 daumeditor 7.x 를 jQuery 와 붙여서 ajax로 페이지를 호출했을때
불려온 페이지에 있던 Javascript 에서 계속 Editor not defined.(fireBug나 크롬개발자 도구에서 확인) 에러가 발생.

해결법은 아주 쉬웠다.
javascript 로딩순서를 daumeditor 먼저 로딩해주면 되는 것. T_T;


    <!-- jQuery 보다 먼저 loading. -->
    <link rel="stylesheet" href="lib/daumeditor/css/editor.css" type="text/css" charset="utf-8"/>
    <script type="text/javascript" charset="utf-8" src="lib/daumeditor/js/editor_loader.js"></script>

    <link href="./lib/dropdownmenu/style.css" rel="stylesheet" type="text/css" />
    <link href="./lib/jquery-ui/themes/cupertino/jquery.ui.all.css" rel="stylesheet" type="text/css" /> 
    <link href="./css/designTable.css" rel="stylesheet" type="text/css" /> 
    <script src="./lib/jquery/jquery.min.js"></script> 
    <script src="./lib/jquery-ui/jquery-ui.min.js"></script> 


혹여 똑같은 에러를 범하는 분들이 있을까봐!