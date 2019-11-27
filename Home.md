Welcome to the haproxy wiki!

## build
```
# download sources
spectool -g -R SPECS/haproxy.spec

# install build deps
yum-builddep SPECS/haproxy.spec

# build rpm
rpmbuild -bb SPECS/haproxy.spec
```