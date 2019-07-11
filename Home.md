```	
$(function() {
console.log("hello start");
$('#main-menu > ul').prepend('<li class="activity"><a href="/issues/new">new issue</a></li>');
console.log("hello end");
console.log($('#main-menu').html());
});
```