0. Modify 用户先配置config.json (用户名，密码，语言(所有语言支持见language.json))
1. 运行parse.py+比赛id，通过URL获取比赛页面
2. 通过HTML分析出所有题目的名字
3. 通过题目名字得到URL，获取题目页面，分析HTML，得到样例输入输出
4. 根据语言配置建立文件夹，并复制模板程序，测试程序，提交程序，生成state.json(比赛id，语言value，程序后缀)，和上面分析得到的样例
5. 测试[可选]自己运行测试代码
6. 提交[可选]根据state.json（比赛id，语言，后缀）和最外层的config.json（用户名和密码）,和用户传递的题号(如A)，直接提交
7. 通过codeforces提供的api查询提交结果并显示
