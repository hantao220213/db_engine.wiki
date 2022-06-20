编译：
1.	mvn install -DskipTests
2.	dac 编译报错 ui-cli timeout 如下操作：
	1.确保nodejs 和pom.xml 版本一致；
	2.确保nodejs 的版本和npm版本对应；
	3.更新国内的npm 源。
	4.执行错误提示的命令，直到成功。
	注意:（npm install --no-save --prefer-offline --no-audit 错误，运行npm config set strict-ssl false 然后再执行错误提示命令）
	5.单独编译dac/ui/
	

git fetch --all  
git reset --hard origin/master 
git pull