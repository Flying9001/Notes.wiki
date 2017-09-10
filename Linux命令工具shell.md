## Linux 命令行工具 bash

<pre><code>
bash 
    ~/.bash_history : 使用 bash 的历史记录(在使用者的 home 目录下)
    命令补全 : 在输入一个不完整指令的时候按下 [Table] 键可以补全确定唯一的命令,如果根据输入的不完整指令不能确定唯一指令
                则可以双击 [Table] 查看所有的可能指令
    设置别名(alias) : alias ll="ls -l" (仅限于本用户本次登录)
    type [option] command : 查看命令是否为 bash 内置命令
        -a : 将所有包含该 command 命令的路径都显示出来,包括 alias 和 PATH 中定义的
    \ : 转译字符(eg: 按下\+_[Enter] 则是换行,而不是执行)
    echo : 打印信息,输出信息 eg: echo $PATH
    变量设定 : name='hahaha' (注意单双引号区别,单引号过滤特殊字符属性;双引号保留特殊字符原有属性) 
    取消变量 : unset name
    取变量 : $variable,${variable}  (推荐使用 ${variable},因为在取数组类型变量(array)的时候必须要这样才可以取到 eg: ${arr[1]})
    PS1变量: 用于设置命令行前边的显示属性,具体设置可参考网络 
             eg: [ljq@learn ~ 02:03 #82]$
    export variable : 可以让子程序共享父程序的变量(将局部变量/自定义变量变成环境变量/全局变量) eg: export : 查看当前共享的变量
            export PS1 : 共享 PS1 这个变量
    变量操作:
        read [option] variable : 读取键盘输入的变量
            -p : 后面接提示语
            -t : 后面接等待的时间(单位: s),超过时间将不会等待
        declare/typeset [option] variable : 声明变量类型
            -a : 将变量声明为数组类型(array)
            -i : 将变量声明为整数类型(integer)
            -p : 列出变量的类型属性以及变量值 eg: declare -p sum  : 列出 sum 变量的属性和变量值(eg: $ declare -ir sum="300")
            -r : 将变量声明为只读类型(readonly),该变量不可被更改,也不能unset
            -x : 将变量声明为环境变量,相当于 export
            使用 "+" 可以将相关类型取消 eg: declare +r tmp  : 将 tmp 变量的只读性取消
            
     

  
</ode></pre>
