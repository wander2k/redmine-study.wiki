```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>菜鸟教程(runoob.com)</title>
	
	
<script src="https://cdn.staticfile.org/jquery/1.10.2/jquery.min.js">
</script>	
	
<script language="javascript">        
    $(document).ready(function() {        
    	//绑定下拉框change事件，当下来框改变时调用 SelectChange()方法        
    	$("#selectID1").change(function() { 
			SelectChange(); 
		});
		
		$("#btn1").click(function (){
			$("div").data("greeting", "Hello World");
		});
		$("#btn2").click(function(){
			alert($("div").data("greeting"));
		});

		$("#btn3").on("click", function(){
			aa();
		});
		
		$("#selectID3").hide();
		
    })        

    function SelectChange() {        

        //获取下拉框选中项的text属性值        
        var selectText = $("#selectID1").find("option:selected").text();        
        alert("text:" + selectText);        

        //获取下拉框选中项的value属性值        
        var selectValue = $("#selectID1").val();        
        alert("value:" + selectValue);        

        //获取下拉框选中项的index属性值        
        //var selectIndex = $("#selectID1").get(0).selectedIndex;        
        //alert(selectIndex); 
       
        //获取下拉框最大的index属性值       
        //var selectMaxIndex = $("#selectID option:last").attr("index");        
        //alert(selectMaxIndex);    
		
		if (selectValue == "2") {
			console.log("selected 2");
			$("#selectID2").val("b");
		}
		
		if (selectValue == "3") {
			//resetSelectionFor3();
			$("#selectID3").show();
			$("#selectID2").hide();
		} else {
			$("#selectID3").hide();
			$("#selectID2").show();
		
		}			
		
    }    

    function aa() {   
		console.log("aa called");
        //设置下拉框index属性为5的选项 选中        
        $("#selectID1").get(0).selectedIndex = 5;      
    }    

    function bb() {      
  
        //设置下拉框value属性为4的选项 选中        
        $("#selectID").val(4);    
    }    

    function cc() {     
   
        //设置下拉框text属性为5的选项 选中         
        $("#selectID option[text=5]").attr("selected", "selected");
        $("#yyt option:contains('5')").attr("selected", true);
    }    

    function dd() {       
 
        //在下拉框最后添加一个选项        
        $("#selectID").append("<option value='7'>7</option>");    
    }    
  
    function ee() {     
   
        //在下拉框最前添加一个选项        
        $("#selectID").prepend("<option value='0'>0</option>")    
  }    

    function ff() { 
       
        //移除下拉框最后一个选项        
        $("#selectID option:last").remove();   
  }    

    function gg() { 
      
        //移除下拉框 index属性为1的选项        
        $("#selectID option[index=1]").remove();    
  }    

    function hh() {     
  
        //移除下拉框 value属性为4的选项        
        $("#selectID option[value=4]").remove();    
  }    

    function ii() {        

        //移除下拉框 text属性为5的选项        
        $("#selectID option[text=5]").remove();    
    }      
	
	function resetSelectionFor3() {
		var characters = {
        	"aa": "xxx",
        	"bb": 'yyy',
    	},
    	$select = $('#selectID2'),
    	$option;
		$select.children().remove();

		$.each(characters, function (value, name) {
	    	$option = $('<option>')
    		    .val(value)
        		.text(name);
    		$select.append($option);
		});
	
	}
</script>	
</head>
<body>

<button id="btn1">将数据附加到div元素</button><br>
<button id="btn2">获取数据附加到div元素</button>
	<button id="btn3">test</button>
<div></div>
<select id="selectID1"  name="">        
    <option value="1">1</option>        
    <option value="2">2</option>        
    <option value="3">3</option>        
    <option value="4">4</option>        
    <option value="5">5</option>        
    <option value="6">6</option>    
</select>
<select id="selectID2"  name="">        
    <option value="a">a</option>        
    <option value="b">b</option>        
    <option value="c">c</option>        
    <option value="d">d</option>        
    <option value="5">e</option>        
    <option value="6">f</option>    
</select>
<select id="selectID3"  name="">        
    <option value="a1">a1</option>        
    <option value="b2">b2</option>        
    <option value="c3">c3</option>        
    <option value="d4">d4</option>        
    <option value="e5">e5</option>        
    <option value="f6">f6</option>    
</select>
</body>
</html>
```