Welcome to the spring-dynamic-profiles wiki!

# yuml.me



```
[<<@Service>>;Business|doSomething(data)]
[<<@Component>>;Ftp|send(data)]
[<<@Component>>;Mail|send(data)]
[<<@Service>>;MoreBusiness|doSomething(data)]

[Business]--[Mail]
[Mail]^-.-[DefaultMail]
[Mail]^-.-[DummyMail]
[Business]--[Ftp]
[Ftp]^-.-[DefaultFtp]
[Ftp]^-.-[DummyFtp]
```
