The 'Capacity' section of you Teletraan is for specifying host names and group names associated with your environment.
More specifically, what is defined in your host-info file on your hosts. 
For example: 

```
>cat /mnt/deployd/host_info 
groups=prod,servicex
id=i-dcbcee23
host=service-x-001
```

Using this example, here are some instructions on how to set up this host in your Capacity config. 

1) Navigate to your environment landing page and click 'Configure'. Then click 'Capacity'.
![](https://github.com/pinterest/teletraan/blob/master/docs/misc/images/EnvConfigureButton.png)

2) There are two fields on this page, hosts and groups. You could specify the host above in multiple ways:
- You could simply specify the host individually with its host-info defined name: service-x-001
![](https://github.com/pinterest/teletraan/blob/master/docs/misc/images/CapacityName.png)
- You can also specify the host based on the defined group in host-info. For instance if this environment deploys for hosts in group 'servicex' we can put 'servicex' in the group field.
![](https://github.com/pinterest/teletraan/blob/master/docs/misc/images/CapacityGroup.png)

3) Click 'Save' to save your changes.