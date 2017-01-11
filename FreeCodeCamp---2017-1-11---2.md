jQuery

```js

$("#target1").addClass("btn btn-primary");
$("#target1").removeClass("btn-default");


$("#target1").css("color", "red");
$("#target1").prop("disabled", true);
$("#target4").text("<em>Text</em>");
$("#target4").html("<em>#target4</em>");
$("#target4").remove();

// 移动元素
$("#target2").appendTo("#right-well");
// clone() 拷贝元素
$("#target5").clone().appendTo("#left-well");
// parent()
$("#target1").parent().css("background-color", "blue");
// children()
$("#right-well").children().css("color", "orange");
// :nth-child(n)
$(".target:nth-child(2)").addClass("animated bounce");
// :even
$(".target:even").addClass("animated shake");

$("body").addClass("animated hinge");
```