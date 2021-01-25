# How to install (CentOS 7):

### Adding epel repo:
1. yum install epel-release -y
2. yum update -y

### Adding fedorainfracloud repo:
3. yum install yum-utils yum-plugin-copr -y
4. yum copr enable denysp/sems -y

### Installing main SEMS packet:
5. yum install sems -y

### Installing all additional packets:
6. yum --disablerepo="*" --enablerepo="copr:copr.fedorainfracloud.org:denysp:sems" list available
```Available Packages
bcg729.x86_64                                                                 1.0.4-4.el7                                                                copr:copr.fedorainfracloud.org:denysp:sems
bcg729-debuginfo.x86_64                                                       1.0.4-4.el7                                                                copr:copr.fedorainfracloud.org:denysp:sems
bcg729-devel.x86_64                                                           1.0.4-4.el7                                                                copr:copr.fedorainfracloud.org:denysp:sems
sems-conference.x86_64                                                        1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-debuginfo.x86_64                                                         1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-diameter_client.x86_64                                                   1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-dsm.x86_64                                                               1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-early_announce.x86_64                                                    1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-g722.x86_64                                                              1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-g729.x86_64                                                              1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-gsm.x86_64                                                               1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-ilbc.x86_64                                                              1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-mp3.x86_64                                                               1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-opus.x86_64                                                              1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-speex.x86_64                                                             1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
sems-xmlrpc2di.x86_64                                                         1.7.0-1.202101220958.el7                                                   copr:copr.fedorainfracloud.org:denysp:sems
```

7. yum --disablerepo="epel" install sems-\* -y



