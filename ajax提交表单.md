### 对于ajax提交表单的一些见解
#### 要实现ajax提交表单，需要在表单定义时加上`onsubmit (return false)`
#### 作用是为了防止表单提交，一旦加上这个，正常的表单提交将不会进行，
#### 通过ajax实现的是表单的部分刷新提交，即通过另外定义一个submit时间，在事件中重新提交一次表单
#### 为了防止无限自动提交，需要`return false`
#### 例如
#### `<form action ='' method = 'post' id='myForm' onsubmit="return false"> </form>`
#### `<script> $('#myForm').submit(function{//do ajax return false;}); <script/>`