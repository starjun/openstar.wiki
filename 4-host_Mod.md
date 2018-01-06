host_Mod 基于域名网站的私有规则模块

**（对应配置文件：conf_json/host_json/host_Mod.json 开关配置 conf_json/host_json/xxx.json 具体xxx域名的规则配置）**

该模块是整个访问控制的第四步，是基于host的私有规则配置，和其他 `host` 不会有交叉影响

```

[

    {
        "state": "on",
        # 本条规则开关 on = 开启，off = 关闭
        "action": ["allow","uri"],
        # 匹配第一个是动作，第二个匹配位置
        "uri": ["\\.(css|js|flv|swf|woff|txt)$","jio"]
        # 匹配uri的条件
    },
    {
        "state": "on",
        "action":["log","referer"],
        "uri": ["\\.(gif|jpg|png|jpeg|bmp|ico)$","jio"],
        "referer": ["hao123","in",true]        
    },
    {
        "state": "on",
        "action":["deny","useragent"],
        "useragent": ["baidu","in"]
    },
    {
        "state": "on",
        "action":["deny","app_ext"],
        "uri": ["/post.html",""],
        "post_form":1024,
        "app_ext":[
        ["post_form",["\\.(jpg|jpeg|png|webp|gif)$","jio",["image0",2],true],"or"],
        ["post_form",["(;|-|/)","jio",["image0",2]]]
        ]
    },
    {
        "state": "on",
        "action":["deny","network"],
        "network":{"maxReqs":30,"pTime":10,"blackTime":600},
        "uri": ["/index.html",""]
    }
]
```