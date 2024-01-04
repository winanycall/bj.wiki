<!DOCTYPE html>
<html>
 <head>
  <meta charset="utf-8" />
  <title>课表倒计时</title>
  <link rel="stylesheet" href="style.css">
 </head>
 <body>
  <div class="container">
<script type="text/javascript">
var d=new Date()
var weekday=new Array(7)
weekday[0]="英 英 英 化 化 化 生 生 生 限 限"
weekday[1]="语 生 物 数 英 英 地 化 语 数 英"
weekday[2]="数 政 化 物 生 英 英 历 信 语 数"
weekday[3]="物 数 数 化 研 数 地 英 体 语 生"
weekday[4]="英 语 生 信 美 语 英 物 数 自 化"
weekday[5]="化 英 语 语 政 生 物 体 数 历 班"
weekday[6]="语 语 语 物 数 数 数 数 物 物 洗"
document.write("<h2><span>早 ① ② ③ ④ 午 ⑤ ⑥ ⑦ ⑧ ⑨ </span></h2>")
document.write("<h2><span>"+weekday[d.getDay()]+"</span></h2>")
document.write("</br>");
</script>
                         <h2><span>【拼搏成就梦想,奋斗铸就辉煌。】</span> 2023.11.14</h2>
    <div class="countdown">
     <div id="day">NA</div>
     <div id="hour">NA</div>
     <div id="minute">NA</div>
     <div id="second">NA</div>
    </div>
   </div>
  </body>
</html>
<script type="text/javascript">

 function getEndTime(myYear){
  var myEndTime = new Date(''+myYear+'/11/14 08:30:00');
  return myEndTime;
 }

 function countDown(){
  var mydate = new Date();
  var year = '2023';
  var EndTime = getEndTime(year);
  var NowTime = new Date();
  if( (EndTime.getTime() - NowTime.getTime() ) < 0){
   year = mydate.getFullYear() + 1;
   EndTime = getEndTime(year);
  }
  var t = EndTime.getTime() - NowTime.getTime();



  var d=Math.floor(t/1000/60/60/24);
  var h=Math.floor(t/1000/60/60%24);
  var m=Math.floor(t/1000/60%60);
  var s=Math.floor(t/1000%60);

  document.getElementById('day').innerText = d;
  document.getElementById('hour').innerText = h;
  document.getElementById('minute').innerText = m;
  document.getElementById('second').innerText = s;
 } 
 setInterval(countDown,1000)
</script>
