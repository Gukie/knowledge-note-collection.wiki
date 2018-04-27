### 命令模式： 生产者跟消费者模式，生产跟消费解耦，任务通过一个一个的命令的形式出现
### 建造者模式： 适合构建一个复杂的对象. 比如：
   1. buildPart1
   2. buildPart2
   3. buildPart3
包含：
- 一个 抽象的builder，包含 buildPart1(),buildPart2(),buildPart3()
- 多个具体的Builder，比如BuilderA，BuilderB.
- 有一个中间的构建者，比如BuilderWrapper. 包含一个build方法，里面会依次调用 buildPart1(),buildPart2(),buildPart3()


### 模板模式:
一个模板，适用多个地方. 
使用到的时候，一般是以abstract的方式使用，在 abstract 类中，将共用的实现定义好. 然后再定义一个方法，里面组装了所有的模板方法
该模式跟建造者模式的区别是，抽象共用的方法到 abstract类中

### 装饰模式
一般，将核心基础的东西，定义在一个地方.
当有多个场景出现的时候，对核心基础的场景进行装饰，增加适合当前场景的 字段与方法. 这样不会影响 核心的场景，同时也可以适用各种不同的场景

适用的场景： 对已有系统的升级改造
或者是 DTO的一些升级，改造


