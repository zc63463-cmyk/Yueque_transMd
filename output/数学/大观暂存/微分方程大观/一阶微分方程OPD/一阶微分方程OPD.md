> 盯住目标 - 检索思路 - 细节处理
> 类型一览 : 
![image.png](./一阶微分方程OPD.assert/1751201470845-4c44ee55-dbc6-49fc-b5be-6b7bb10a7469.png)



​
## 可分离变量方程 - B1
> ![image.png](./一阶微分方程OPD.assert/1751184177400-cab34ce0-0325-4157-9e81-3da6d2df136e.png)


> 求解流程 : 分离x与y两边"同时积分"![image.png](./一阶微分方程OPD.assert/1751184236655-69e3dfdf-b9ea-40bf-b03b-650a55ba9c05.png)


## y'= [ ] - 整体换元
> ![image.png](./一阶微分方程OPD.assert/1751184448927-133aeea7-aaa1-4774-8f88-76e56b3a2973.png)


> Main Step : ②引入用于"trans"の等式约束 y~x->u~x

### 齐次方程- f(y/x)
> ![image.png](./一阶微分方程OPD.assert/1751184609147-e4d77f35-f669-49ff-bbdb-96034df6c31b.png)


### 线性组合-f(ax+by)
> ![image.png](./一阶微分方程OPD.assert/1751184878837-7859a3bc-65d7-4732-a011-a4c51d48a3d6.png)


题目解析 : 24年数一
> ![image.png](./一阶微分方程OPD.assert/1751202287775-e00da2e4-ee2f-436d-8ddb-30243b5e5092.png)


> **要点***** : **整体代换**
**Connection : 回到基本逻辑-换元**

- "倒代换"->于是我们可以引入"倒一倒"操作 : 
- ![image.png](./一阶微分方程OPD.assert/1751202638627-e5daf05b-f752-44e8-bfa9-e6dd2638d087.png)

- "凑微分" -> 如: 处理"框框y撇"の情况 :
- 基本**变形**技巧 : **同除**

---
## 一阶线性(非)齐次 - B2
### 标准一阶线性
> ![image.png](./一阶微分方程OPD.assert/1751185676874-363516fb-40ca-404b-9de1-c5a145e709a2.png)


> 求解:
> ![image.png](./一阶微分方程OPD.assert/1751185732546-2d49a539-cb7c-4b99-abb8-b068f60ad7d4.png)


公式使用注意事项 : e^{-\int \frac 1 x dx} = e^{-ln
x}
![数学公式](./一阶微分方程OPD.assert/c6cb9c562680472cf6d88994c310522c.svg)
,此时无需加"|绝对值|"

- **Reason** : 定义域扩充 {REMAIN}
[**题型一**] : **框框y'** ->(凑微分) (\square

![数学公式](./一阶微分方程OPD.assert/81d4ed6ceae5527bd86a5cc787bab9b1.svg)
)'

---
![image.png](./一阶微分方程OPD.assert/1751199118066-2b418e5f-0f48-459f-80ae-f5046f3b1251.png)

![image.png](./一阶微分方程OPD.assert/1751199144253-fe0f2c2c-6a50-4c35-857d-03ff79497143.png)

![image.png](./一阶微分方程OPD.assert/1751199174499-654ad2ff-a2ab-4c49-9711-d1faefaaf08c.png)

题目解析 : 三角y撇
> ![image.png](./一阶微分方程OPD.assert/1751204974459-afc52804-fc50-4a0d-8541-2a7327ed8bff.png)


> 求解 : 同乘cosy构造siny'
![数学公式](./一阶微分方程OPD.assert/d4f5b6f2d624130c5a12b75df8f43c7a.svg)

> ![image.png](./一阶微分方程OPD.assert/1751205244323-691959a9-f349-4a24-8336-87ed35e99653.png)



还有这些例子:
> > ![image.png](./一阶微分方程OPD.assert/1751205459981-1ccdd7d1-48df-4b96-8798-282fa6020bc8.png)



补充 : 其他y撇
> 


---
[**题型二**] : 变换至"标准"形式"**套公式**"
题目解析 : 2025数三
> ![image.png](./一阶微分方程OPD.assert/1751204233850-f9c4f0b2-868b-4ff5-9334-d1b2aec0dfe8.png)


> 求解 : ①同除x并②移项

### 伯努利方程
> [+] : Q(x)y^α
![数学公式](./一阶微分方程OPD.assert/b8bedd6afa1b08eb1dd5f534c388e9c2.svg)


> ![image.png](./一阶微分方程OPD.assert/1751201034952-cb4f0a0d-1d5b-4173-a287-bd814232101f.png)


![image.png](./一阶微分方程OPD.assert/1751201178741-68ab9691-13b3-46cb-a655-89212c0ce00f.png)

![image.png](./一阶微分方程OPD.assert/1751201198359-4b71ac77-c60c-4f44-b678-76eef3054f51.png)

![image.png](./一阶微分方程OPD.assert/1751201211003-74108510-0891-42a4-98ce-91796e093122.png)

> 同除-消去右边y, 整凑-左边凑成(y^{1-n})'
![数学公式](./一阶微分方程OPD.assert/3ea47165f6d40a75349ef5ae7eb8cd1f.svg)
->back to 标准一阶线性

## 微分平位结构
> ![image.png](./一阶微分方程OPD.assert/1751199264692-71741606-9cc1-4419-b240-ffcd4a78f723.png)
![image.png](./一阶微分方程OPD.assert/1751199471094-a7dff954-6765-4284-980b-dcd93f3f3e24.png)


#### 转为"可分离"变量
#### 转为"齐次结构"
> ![image.png](./一阶微分方程OPD.assert/1761648733699-db464d48-a39d-4529-a622-59c62d2a8716.png)


> **注解** : 如何理解同除dy/dx前的系数?  → **盯住目标** : ![image.png](./一阶微分方程OPD.assert/1761648837471-2a9a76d1-408b-4328-8919-9cb4f8fadd4e.png)
;

题目解析:   2025数二 [一题多解]> ![image.png](./一阶微分方程OPD.assert/1751205887781-9ab6094f-466a-4c4f-b567-3be55e0ae36c.png)


方法一 : 齐次方程 -- 采用"同除"
> > 注意有"齐一次",:齐二次"


> 
- 总体流程还是挺多的
方法二 : 全微分方程 -- 偏积分
> Step0: 判定其为"全微分方程"の形式
![image.png](./一阶微分方程OPD.assert/1751206532796-ae6ba4ab-7217-4ce4-b636-b4a87859e586.png)


> Step1: 一积定形
![image.png](./一阶微分方程OPD.assert/1751206642946-e80400d4-8054-4d24-b4ec-4dffa2195fc9.png)


> Step2: 再导定参 -- 参函数 C(y)
![image.png](./一阶微分方程OPD.assert/1751206698932-e7a80dd7-6151-492f-bee2-211fd4cf6cc4.png)


> Step3 : 条件定参 -- 参常数 C
![image.png](./一阶微分方程OPD.assert/1751206761193-201ea2c7-4f6c-4f8f-a55e-7b550886806d.png)


> 注意事项 : 对u(x,y)的全微方程,即du的积分,其中du=0,则u(x,y)=C
> ![image.png](./一阶微分方程OPD.assert/1751206981498-269acec2-493b-4804-af7d-1a3aed3ddb45.png)



方法三 : 全微分方程 -- 凑微分
> > 基于 : d(xy)=xdy+ydx
![数学公式](./一阶微分方程OPD.assert/12e8d2d7246edf6a1f492a8de01a7d9b.svg)



> ![image.png](./一阶微分方程OPD.assert/1751207269078-06985bb4-8eb5-4dd9-a651-e1d9dd8906a8.png)


> ![image.png](./一阶微分方程OPD.assert/1751207294910-f9416534-fb2e-4448-9a27-2c995540c0ed.png)


#### "非齐次结构"->divided into
![image.png](./一阶微分方程OPD.assert/1751199727992-b35fb8c9-d67c-42c0-9e29-c30875be71c0.png)

![image.png](./一阶微分方程OPD.assert/1751199781338-f53baf85-b85d-4e7d-9f08-ea211ebbc26e.png)

![image.png](./一阶微分方程OPD.assert/1751199862092-233f4245-8269-41ed-b3d8-a833c593fc9e.png)

#### 全微分方程
> ![image.png](./一阶微分方程OPD.assert/1751200339853-f94b768f-9fcc-484c-8e95-a1e315d5fceb.png)


> 注意事项 : 先进行"判别" : 全微分方程的条件, 满足\boxed{ \frac{\partial P}{\partial y} = \frac{\partial Q}{\partial x} }

![数学公式](./一阶微分方程OPD.assert/feea7494a64a61104f72d6952f697045.svg)


![image.png](./一阶微分方程OPD.assert/1751200607014-c255e307-6728-425c-bcbb-5d7a2c4b8f87.png)


> 即"乘法求导法则"

![image.png](./一阶微分方程OPD.assert/1751200627852-d5914210-6853-441e-b217-2db6d46cffac.png)
​
> core : \square' d(\bigcirc) + \bigcirc'
d(\square)

![数学公式](./一阶微分方程OPD.assert/9db81b0ef8244c1d63ea895ba86cef50.svg)


![image.png](./一阶微分方程OPD.assert/1751200650596-4dc0bbce-cb25-4d95-92d3-59c81c9e019b.png)

> R~~EMAIN ~~~~: 对于"三.二类线-取折线"并不熟悉~~
> 
- 偏积分 : 一积定"形", 再导定参(函) , 条件定参(常)

