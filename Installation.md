# Install asterisk
#### Need asterisk-13
#### See http://asterisk.org

# Install zmq-manager
#### See https://github.com/pchero/asterisk-zmq

# Install olive
## Requires
#### zeromq
- Upper than zeromq-3.2.5
- http://zeromq.org

#### libevent2
- Upper than libevent-2.0.21
- http://libevent.org

#### libevhtp
- Upper than libevhtp-1.2
- https://github.com/ellzey/libevhtp

#### libjansson
- Upper than libjansson-2.5
- http://www.digip.org/jansson

#### mysql
- Upper than mysql-server-5.6

#### libmysqlclient
- Upper than libmysqlclient18

#### logstash
- http://logstash.net

## Install
#### Database
- cd db_scripts
- mysql -u root -p olive < create.sql

#### source
- cd src
- bmake or pmake
