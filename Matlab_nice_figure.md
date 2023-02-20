# 为了让matlab画图漂亮的工具包
Toolbox name : [FigTools](https://github.com/ThomasBeauduin/FigTools)

## Program sample
```s = tf('s');
G1 = 1/(s+1);
G2 = 2*(s+0.5)/(s+1)^2;
[y1,t1] = step(G1);
[y2,t2] = step(G2);

hfig = figure;
plot(t1,y1,'b-'); hold on;
plot(t2,y2,'r-');
xlabel('Time [s]');
ylabel('Position [m]');
legend('$G_1$','$G_2$');
title('Step response');
pfig = pubfig(hfig);
pfig.LegendLoc = 'best';

%%%%%%%%pubfig包中还有其他设置函数%%%%%%%%%%%%%%%%
%pfig.FontSize
%pfig.MarkerSize
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%


%expfig('plot/step','-pdf','-emf','-png');
```
## 安装方式
For Win：从github上直接下载压缩包
For Linux: git clone <url>

在matlab中的**添加设置路径(set path)**中添加**src**文件夹
![image](https://user-images.githubusercontent.com/125642743/219880671-9be7d654-b8b2-46b9-bec3-38a8a1abaa41.png)

![image](https://user-images.githubusercontent.com/125642743/219880715-03538fe1-b4ee-459f-a57e-3f44564a2f41.png)

## 图中线条颜色配色
配色方案一：
---
<img width="607" alt="image" src="https://user-images.githubusercontent.com/125642743/220033054-cfee8571-983e-4fa6-ba8f-ec168d70b9d4.png">

配色方案二：
---
<img width="605" alt="image" src="https://user-images.githubusercontent.com/125642743/220033220-300a70da-2d95-46db-b53c-b97ad6e07eee.png">

配色方案三（更适用于柱状图，圆饼图）：
---
<img width="599" alt="image" src="https://user-images.githubusercontent.com/125642743/220033404-c3abef26-b333-4bc5-a2ca-a3a5374443b0.png">

### 应用示例
```s = tf('s');
G1 = 1/(s+1);
G2 = 2*(s+0.5)/(s+1)^2;
[y1,t1] = step(G1);
[y2,t2] = step(G2);

%%define the color of Lines%%
Line1color = dec2hex([191 030 046]); %改动此处的RGB值
Line1color = strcat('#', Line1color(1,:), Line1color(2,:), Line1color(3,:));%github wiki中配色方案2
Line2color = dec2hex([003 050 080]);
Line2color = strcat('#', Line2color(1,:), Line2color(2,:), Line2color(3,:));
hfig = figure;
plot(t1,y1,Color=Line1color); hold on;
plot(t2,y2,Color=Line2color);
xlabel('Time [s]');
ylabel('Position [m]');
legend('$G_1$','$G_2$');
title('Step response');
pfig = pubfig(hfig);
pfig.LegendLoc = 'best';
```
<img width="561" alt="image" src="https://user-images.githubusercontent.com/125642743/220036885-228aff8e-4064-4b76-94da-0c93db7a5948.png">





