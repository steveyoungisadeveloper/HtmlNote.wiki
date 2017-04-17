Welcome to the HtmlNote wiki!    

flex是CSS中的弹性盒子语法   
  
以下为参考手册[Flex-参考手册](https://developer.mozilla.org/zh-CN/docs/Web/CSS/CSS_Flexible_Box_Layout/Using_CSS_flexible_boxes)  
  
>#CSS代码
```CSS
.container {
    background: cornflowerblue;
    width: 500px;
    height: 300px;
    /*border: 1px solid black;*/
    /*-----------Start-------------------------------------*/
    /*display: inline;*/
    display: flex;
    /*上边为display定义为弹性盒子*/
    flex-direction: row;
    /*主轴方向朝哪*/
    justify-content: center;
    /*主轴上怎样显示'flex-start'*/
    align-items: stretch;
    /*副轴上怎样显示全containor充满 或者 ‘flex-start’*/
    flex-wrap: wrap;
    /*能否换行显示，默认值是不能nowrap*/
    /*---以上均为flex的containor级属性----*/
    /*-----------Over--------------------------------------*/
}

.item {
    background-color: lightgrey;
    /*float: right;*/
    /*display: block;*/
    width: 101px;
    height: 20px;
    margin: auto;
}


/*.item1 {*/


/*    background-color: lightgrey;*/


/*float: right;*/


/*display: block;*/


/*    font-size:2em;*/


/*    width: 100px;*/


/*    height: 50px;*/


/*    margin: 10px;*/


/*align-self:flex-start;*/


/*}*/
```


>#HTML代码
```html
<!DOCTYPE html>
<html>

<head>
<link rel='stylesheet' type='text/css' href='flexbox style.css'>
</head>

<body>
    <div class='container'>
        <div class='item'>Item 1</div>
        <div class='item'>Item 2</div>
        <div class='item'>Item 3</div>
        <div class='item'>Item 4</div>
        <div class='item'>Item 5</div>
    </div>
</body>

</html>

```

