### 包含功能

##### 全局异常处理器

不再需要重复编写 try-catch 代码块，全局异常处理器会自动处理如下异常，记录日志、返回错误码错误消息（参考自《Java开发手册》泰山版错误码），可作为业务系统中的兜底异常处理器。

```java
// 请求方法不支持异常
HttpRequestMethodNotSupportedException
// 缺少所需的请求体异常
HttpMessageNotReadableException
// 请求参数类型不支持异常
HttpMediaTypeNotSupportedException
// 参数缺少异常
MissingServletRequestParameterException
// 404异常
NoHandlerFoundException
// 绑定异常，属于校验异常
BindException
// 请求对象属性不满足校验规则的异常
MethodArgumentNotValidException
// 请求单个参数不满足校验规则的异常
ConstraintViolationException
// 异常父类
Exception
```

##### 异常信息日志记录

使用 @ExceptionHandlerAble 注解，在发生意料之外异常时记录日志信息，包含发生异常的类名、方法名、参数名和参数值。以方便线上异常排查。

##### HTTP 请求监控日志记录

用于监控业务系统中的HTTP请求，记录日志信息包含，请求客户端IP地址、请求URL、HTTP方法、被执行的类全限定名以及被执行方法名称、请求参数、响应数据、被监控方法执行时长以及监控方法与被监控方法总执行时长。

##### Excel 表格校验

包含校验注解和工具类，使用 @EqualsExcelTitle 注解校验Excel表格标题，使用 ExcelValidateUtil 工具类校验Excel表格数据内容，并且可自定义校验规则，例如连接数据库进行用户ID是否存在校验。

##### MultipartFile 校验

包含校验注解和工具类，使用 @EqualsExtensionName 注解校验 MultipartFile 文件扩展名，使用 MultipartFileUtil 工具类进行细粒度校验。

##### HTTP 工具类

封装HTTP请求发送和响应接收，无需手动拼接 JSON 请求参数直接调用方法即可，可自定义重试机制和设置请求头，可基于 HTTPUtil 工具类快速封装出适用于自身业务的 Service 服务。

##### BeanCopyUtil 集合中对象拷贝工具类

用于拷贝 List 集合中的对象属性，可自定义拷贝规则，常用于VO、DTO、DO之间的转换。