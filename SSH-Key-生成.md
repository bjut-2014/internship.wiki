1. 命令行执行：`ssh-keygen -t rsa -C “xx@xx.com”`
2. 生成ssh秘钥，直接三下回车，不用填写东西，最后得到了两个文件：id_rsa和id_rsa.pub
3. 把id_rsa.pub文件里面的公钥添加到github ssh keys里
4. 命令行执行：`ssh git@github.com`，测试是否成功