## refer
- https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#Dependency_Scope

## 依赖的传递性
- 选择哪个dependency. 
>> 当pom.xml中引入的dependency中，有多个同时引用了同一个artifict的时候，距离root最近的那个artifict会被使用
比如 project A的pom.xml中引入了B跟E;他们的依赖路径：
>>-  B->C->D2.0
>>- E->D1.0

>> 如果在A的pom.xml中没有显式的引入D的时候，D1.0会被使用. 因为：
A->E->D1.0 的距离比 A->B->C->D2.0短；而如果直接在pom.xml中引入了D，比如是D3.0则A->D3.0比上面两个都短

- Dependency management
> 该特性一般都是使用在parent 的 pom.xml中，目的是： 达到对子模块中统一用到的artifict进行统一管理(比如对某些artifict进行exclude某些artifict)，子模块只要引用就行了.

- Optional dependencies
> 该特性跟 exclude的作用有点相似. 
比如 Y 项目 依赖 Z 项目. 当X项目依赖Y项目的时候，可以将Z项目定义为optional，这样在build的时候，Z就不会被打包进来

## Dependency Scope
- compile
这是默认的 Scope。 不指定的化，默认是该Scope. 而且被定义为该scope的dependency的会被传播到 引用当前项目的项目中
该scope的artifict会出现在所有的 classpath中. 只要定义了，其他地方就可以使用了

- provided
>该scope跟 compile有点像. 不同的地方是：
>- 在 runtime的时候，使用的是 container中的 artifict
>- 被定义为该scope的artifict不会被传播给 引用当前项目的项目
>- 该scope的artifict只会出现在 compile跟test的 classpath中

- runtime
>- 只会在runtime的时候出现该scope的artifict
>- 编译的时候不会包含该scope的artifict
>- 在runtime跟test的时候classpath会出现
- test
> 只供测试用
- system
> 跟provided很像，不同的是： 需要指定包含当前artifict的jar包，并且在搜索的时候不会去 maven repository中搜索，只会在指定的jar包中搜索
- import
>- 说明将别的项目引入进来. 即会将定义了该scope的artifict对应的dependency引入进来. 
> - 只能在dependencyManagement中出现
