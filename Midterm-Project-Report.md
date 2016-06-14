# 平面地圖探測機模擬
## Objective
在網頁上做出地圖，並且利用三軸加速器操控模擬的探測車去探索地圖。
## 方法概念
### 操控車子
參考了網路上一篇利用鍵盤操控車子移動的網頁code，將其融合上課用過的code，將觸發車子前進、轉彎的條件換成由三軸加速器傳進來的值，並下載適合的圖片調整大小後，放進移動的block，便可做出由三軸加速器控制車子的效果。控制方法為：


三軸加速器前傾 – 前進


三軸加速器直立 – 煞車


三軸加速器後仰 – 倒車


壓住三軸加速器觸控板右側 – 右轉


壓住三軸加速器觸控板左側 – 左轉


Key code


%刷新車子所在位置

    function draw()
    {
   	context = canvas.getContext("2d");
    	context.clearRect(0, 0, 800, 800);
    	context.fillStyle = "rgb(200, 100, 220)";
    	context.fillRect(50, 50, 100, 100);
    	x += (speed*mod) * Math.cos(Math.PI/180 * angle);
    	y += (speed*mod) * Math.sin(Math.PI/180 * angle);
    	context.save();
    	context.translate(x, y);
    	context.rotate(Math.PI/180 * angle);
    	context.drawImage(car, -(car.width/2), -(car.height/2));	
    	context.restore();
    }


模擬車圖：


![](https://github.com/Holapoya/ee240500/blob/master/3.JPG)

%判定車子現在狀態

    function keypress_handler(event)
    {
     	//console.log(event.keyCode);
    	if(go == 1)
    	{
    		mod = 1;
    	}
    	if(go == -1)
    	{
    		mod = -1;
    	}
    	if(way == 2)
    	{
    		angle -= 5;
    	}
    	if(way == 1)
    	{
    		angle+=5;
    	}
    }
    %go是前進後退或剎車的判定條件，而其值又由三軸加速器傳回來的角度data判定；way是左轉或右轉的判定條件，而其值又由三軸加速器傳回來的觸控感應板data判定。
### 傳回三軸加速器的角度和觸控板data
因為在我設計的操控當中不需用到data_x、data_y、data_z(三軸的加速度值)，需要的是三軸加速器的角度和觸控板data(theta、data_TSI，這兩個值在原本的kl25_sensors.c中已有計算得出)，故我修改了kl25_sensors.c的部分code進而將theta、data_TSI寫進xdata檔案裡，以便判定時取用。


Key code

     if (i != sample-1) {
    					fprintf(xdata_fp, "[%d, %d, %d],\n", theta, data_TSI, acc_z);
    				} else { // Last sample does not need a trailing comma for JSON format
    					fprintf(xdata_fp, "[%d, %d, %d] \n", theta, data_TSI, acc_z);
    				}
原code

    if (i != sample-1) {
    					fprintf(xdata_fp, "[%d, %d, %d],\n", acc_x, acc_y, acc_z);
    				} else { // Last sample does not need a trailing comma for JSON format
    					fprintf(xdata_fp, "[%d, %d, %d] \n", acc_x, acc_y, acc_z);
    				}
### 遇到障礙的停止判定
在將自己設計的地圖和車子畫在一起(當然地圖比車子大許多)，之後每次在刷新車子座標之前都簽確認車子下一次出現的位置上有沒有和障礙物(黑色)疊到，若有，則不改變車子的座標；沒有的話則是正常刷新。
自己設計的地圖：


![](https://github.com/Holapoya/ee240500/blob/master/pic2.png)
## 使用的設備及工具
Nitrogen6x board


3-axis accelerometers


C語言


Javascript
## 遇到的問題
一開始在測試的時候車子常常會時不時的不聽使喚，而三軸加速器也常常取data取到一半就卡住了，但是後來借了同學的三軸加速器就變得順暢許多，也可以成功長時間控制車子了。
## Demo結果
(影片中仍是用較易卡住的三軸加速器)

[https://www.youtube.com/watch?v=uZpjlJUO9o0](https://www.youtube.com/watch?v=uZpjlJUO9o0)
