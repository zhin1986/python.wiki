
***
一、计算中文长度（len）

1、定义前面加字母"u"  
>> a=u"你牛"
>> print len(a)

2、定义的时候进行转码decode
>> a="你牛"
>>b=a.decode(utf-8)
>>print len(b)

3、脚本：len.py

>>a="你牛".decode(utf-8)
>>print len(a)

***
二、字符串拼接

1、"abcd"+"efg"

2、占位符:"%s" 表示字符串占位符；"%d"表示数字的占位符。 
>>print "my name is %s zhin" % "zhang"

>>print "my name is %s zhin %s " % ("zhang","ddd")

3、join
>>a="adc"
>>b="efg"
>>"".join([a,b])
***

