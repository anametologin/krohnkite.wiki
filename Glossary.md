### Screen(Output)
By `display`, `output`, `screen` here we mean a physical monitor, and in the vast majority of cases this is what it will be. To configure it in `Krohnkite Settings` we need `outputName`. To know it you there are two ways:
* with `xrandr`
```
xrandr --listmonitors
```
or print only `outputNames`
```
xrandr --listmonitors | awk '{print $4}'
```
* with [KSystemLog](https://github.com/anametologin/krohnkite/wiki/Glossary/_edit#ksystemlog)

### KSystemLog