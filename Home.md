## 参数检查器
类文件./system/base/Checker.php,默认参数必填
### 参数高级配置
配置文件 ./project/common/param.php  
```
return [
    "config_key" => ['comment' => '手机号', 'checker' => [
        "class" => "\unit\action\baseController",
        "method" => "check_config_key",
        "param" => true
    ], "require" => true, "type" => 'int', 'param' => "true","default_value"=>false],
];
```