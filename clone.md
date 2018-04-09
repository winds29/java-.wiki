new 操作符
构造函数
引用（地址）
地址是相同的， 肯定是同一个对象
栈区（引用）堆区（对象）
基本数据类型，对象，
成员变量
哈希值的缓存
反射获取string 的值

//获取String类中的value字段
Field valueFieldOfString = String.class.getDeclaredField("value");
//改变value属性的访问权限
valueFieldOfString.setAccessible(true);
//获取s对象上的value属性的值
char[] value = (char[]) valueFieldOfString.get(s);
//改变value所引用的数组中的第5个字符
value[5] = '_';

浅拷贝 深拷贝
clone 浅拷贝
== equals


