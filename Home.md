GitHub:版本控制系统
1、集中式版本控制系统：必须联网 ，效率低下；
2、分布式版本控制系统：无需中央服务器，安全，高效。
respository:版本库，又称仓库
     创建版本库 ：$mkdir learngit
                $cd learngit
                 $pwd  //显示当前目录
                $git init  //初始化一个仓库，
     添加文件
             $git add ---->$git commit
    查看仓库状态
             $git status
             $git diff //查看当前文件与上次操作的不同之处
             $git log //查看修改记录，时间由近及远
             $git reset //版本回滚  $git reset hard head^
             $cat index.txt  //查看index.txt的内容
             $git reflog   //查看历史命令
     

