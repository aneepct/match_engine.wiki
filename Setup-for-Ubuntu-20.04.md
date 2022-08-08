`MatchEngine build & HTTP-RPC API test guide`
 `- aneep, 2022.08.08`


`Donation`
`If this project help you reduce time to develop, you can give me a cup of coffee :)`

`(USDT - ERC20) -> 0x27f2fc6CdCE6b97E74c00AEC69B39eAC7a812BD6`
`(USDT - TRC20) -> TS8UAjuvjgDtABEeLevNKjqyWLTooh7mub`
`(Bitcoin) -> bc1q7v06hesr6hz3de2p2v7nxwdv37lw52le9e438m`
`(Ethereum) -> 0x27f2fc6CdCE6b97E74c00AEC69B39eAC7a812BD6`



`--------------------------------------------`
`Environment`
`--------------------------------------------`
 `- Ubuntu 20.04 LTS x86_64 (with MySQL 8.x)`



`--------------------------------------------`
`Directory tree`
`Base dir: viabtc_exchange`
`--------------------------------------------`
`viabtc_exchange`
    `/librdkafka`
    `/viabtc_exchange_server`



`Note: SEE 'Installation' first`



`--------------------------------------------`
`ViaBTC`
`--------------------------------------------`
`https://github.com/aneepct/match_engine`

`$ git clone https://github.com/aneepct/match_engine.git`


`--------------------------------------------`
`zookeeper`
`--------------------------------------------`
`https://phoenixnap.com/kb/install-apache-zookeeper`
`https://zookeeper.apache.org/releases.html`

`--------------------------------------------`
`kafka`
`--------------------------------------------`
`Install JAVA and setup JAVA_HOME path first`
`https://linuxhostsupport.com/blog/how-to-install-apache-kafka-on-ubuntu-16-04/`
`https://kafka.apache.org/downloads`

`--------------------------------------------`
`librdkafka`
`--------------------------------------------`
`https://github.com/aneepct/librdkafka`
`$ git clone https://github.com/aneepct/librdkafka.git`


`--------------------------------------------`
`MySQL`
`--------------------------------------------`
`https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04`

`--------------------------------------------`
`Redis`
`--------------------------------------------`
`sudo apt-get install -y redis-*`

`--------------------------------------------`
`Redis-Sentinel`
`--------------------------------------------`
`mkdir /usr/local/redis-ms`
`cd /usr/local/redis-ms/`
`mkdir 26381`
`mkdir 26382`
`mkdir 26383`

`cp  /etc/redis/sentinel.conf  ./26381/`
`cp  /etc/redis/sentinel.conf  ./26382/`
`cp  /etc/redis/sentinel.conf  ./26383/`

`// setup this for all sentinel.conf`
`bind 0.0.0.0`
`port 26381`
`dir "/usr/local/redis-ms/26381"`
`sentinel monitor mymaster 127.0.0.1 6379 2`

`redis-sentinel   /usr/local/redis-ms/26381/sentinel.conf &`
`redis-sentinel   /usr/local/redis-ms/26382/sentinel.conf &`
`redis-sentinel   /usr/local/redis-ms/26383/sentinel.conf &`


`--------------------------------------------`
`Installation`
`--------------------------------------------`
`$ sudo apt-get install libcurl3 libcurl3-gnutls libcurl3-nss libcurl4-gnutls-dev libcurl4-nss-dev libcurlpp-dev libcurl4-openssl-dev `
`$ sudo apt-get install libmysqlclient-dev`
`$ sudo apt-get install libjansson-dev`
`$ sudo apt-get install libmpdec-dev`
`$ sudo apt-get install libev-dev`
`$ sudo apt-get install liblz4-dev`


`$ sudo apt-get update`
`$ sudo apt-get install \`
    `apt-transport-https \`
    `ca-certificates \`
    `curl \`
    `gnupg-agent \`
    `software-properties-common`



`// librdkafka`
`$ git clone https://github.com/aneepct/librdkafka.git`
`$ cd librdkafka`
`$ ./configure`
`$ make`
`$ ln -s ./src ./librdkafka`

`// Ubuntu 20.04: python3 installed only (there's no symlink /usr/bin/python)`
`$ sudo ln -s /usr/bin/python3 /usr/bin/python`


`// Redis-Sentinel`
`// SEE: above`


`// config.json`
`// Edit <'log path', 'MySQL and Redis DB info', ...>`
`// for all service processes (matchengine, alertcenter, readhistory, accesshttp, accessws, marketprice)`


`// Imports SQL schema`
`//  - if has an error, insert 'USE trade_history; or USE trade_log;' below 'CREATE database <trade_...>;'`
`//`
`// Edit <DB info> for 'init_trade_history.sh'`
`//`
`$ mysql -h 127.0.0.1<mysql_host> -u root -p < create_trade_history.sql`
`$ mysql -h 127.0.0.1<mysql_host> -u root -p < create_trade_log.sql`
`$ init_trade_history.sh // DB info required`



`// === build === [`
`// Ubuntu 20.04: gcc-9`
`// edit makefile.inc [`
`// add to CFLAGS: "-fPIC"`
`CFLAGS  := -Wall -Wno-strict-aliasing -Wno-uninitialized -g -rdynamic -std=gnu99 -fPIC`
`// ]`

`$ cd depends/hiredis && make`
`$ cd network && make`

`$ cd utils`
`// edit makefile [`
`INCS = ... -I ../depends -I ../../librdkafka`
`// ]`
`// MySQL 8.x: replace "my_bool" by "int" [`
`// edit ut_mysql.c`
`// my_bool reconnect = 1; -> int reconnect = 1;`
`// ]`
`$ make`


`$ cd accesshttp`
`// edit makefile [`
`INCS = ... -I ../depends -I ../../librdkafka`
`LIBS = ... -L ../depends/hiredis -L ../../librdkafka/librdkafka ...`
`// Ubuntu 20.04: add "-llz4"`
`// LIBS = ... -L ../depends/hiredis -L ../../librdkafka/librdkafka ... -llz4 ...`
`// ]`
`$ make`


`$ cd accessws`
`// edit makefile [`
`INCS = ... -I ../depends -I ../../librdkafka`
`LIBS = ... -L ../depends/hiredis -L ../../librdkafka/librdkafka ... -lcurl`
`// ]`
`$ make`


`$ cd alertcenter`
`// edit makefile [`
`INCS = ... -I ../depends -I ../../librdkafka`
`LIBS = ... -L ../depends/hiredis -L ../../librdkafka/librdkafka ...`
`// ]`
`$ make`


`$ cd marketprice`
`// edit makefile [`
`INCS = ... -I ../depends -I ../../librdkafka`
`LIBS = ... -L ../depends/hiredis -L ../../librdkafka/librdkafka ...`
`// ]`
`$ make`


`$ cd matchengine`
`// edit makefile [`
`INCS = ... -I ../depends -I ../../librdkafka`
`LIBS = ... -L ../depends/hiredis -L ../../librdkafka/librdkafka ... -lrdkafka -lmysqlclient`
`// ]`
`$ make`

`// Edit 'restart.sh' for matchengine`
`// replace`
`// ./matchengine/matchengine.exe ./matchengine/config.json `
`// by`
`// LD_PRELOAD=../librdkafka/src/librdkafka.so ./matchengine/matchengine.exe ./matchengine/config.json `


`$ cd readhistory`
`// edit makefile [`
`INCS = ... -I ../depends -I ../../librdkafka`
`LIBS = ... -L ../depends/hiredis -L ../../librdkafka/librdkafka ... -lrdkafka -lmysqlclient`
`// ]`
`$ make`


`$ cd test/marketprice`
`// edit makefile [`
`INCS = ... -I ../../depends -I ../../../librdkafka`
`LIBS = ... -L ../../depends/hiredis -L ../../../librdkafka/librdkafka`
`// ]`
`$ make`


`$ cd test/matchengine && make`
`$ cd test/utils && make`
`// === build === ]`



`// === Start === [`
`$ cd matchengine && ./restart.sh`
`$ cd ../alertcenter && ./restart.sh`
`$ cd ../readhistory && ./restart.sh`
`$ cd ../accesshttp && ./restart.sh`
`$ cd ../accessws && ./restart.sh`
`$ cd ../marketprice && ./restart.sh`
`// === Start === ]`



`--------------------------------------------`
`HTTP API`
`--------------------------------------------`
`https://github.com/aneepct/match_engine/wiki/HTTP-Protocol`

`// $ curl http://127.0.0.1:8080/ -d '{"method": "", "params": [], "id": 1}'`



`curl http://127.0.0.1:8080/ -d '{"method": "balance.query", "params": [1, "BTC"], "id": 1}'`
`{`
	`"error": null,`
		`"result": {`
			`"BTC": {`
				`"available": "0",`
				`"freeze": "0"`
			`}`
		`},`
		`"id": 1`
`}`



`// Asset`
`------------------------------------`

`curl http://127.0.0.1:8080/ -d '{"method": "asset.list", "params": [], "id": 1}'`
`curl http://127.0.0.1:8080/ -d '{"method": "asset.summary", "params": [], "id": 1}'`



`// Balance`
`------------------------------------`

`// balance`
`curl http://127.0.0.1:8080/ -d '{"method": "balance.query", "params": [1, "BTC"], "id": 1}'`
`// balance history: limit count: 100`
`curl http://127.0.0.1:8080/ -d '{"method": "balance.history", "params": [1, "BTC", "", 0, 0, 0, 100], "id": 1}'`

`// set`
`curl http://127.0.0.1:8080/ -d '{"method": "balance.update", "params": [1, "BTC", "deposit", 100, "100.1234", {}], "id": 1}'`
`curl http://127.0.0.1:8080/ -d '{"method": "balance.update", "params": [1, "BTC", "deposit", 101, "100.1234", {}], "id": 1}'`
`curl http://127.0.0.1:8080/ -d '{"method": "balance.update", "params": [1, "BTC", "withdraw", 100, "-10.34", {}], "id": 1}'`



`// Trade`
`------------------------------------`

`[Order Book]`

`// Order list: sell`
`curl http://127.0.0.1:8080/ -d '{"method": "order.book", "params": ["BTCBCH", 1, 0, 100], "id": 1}'`

`// Order list: buy`
`curl http://127.0.0.1:8080/ -d '{"method": "order.book", "params": ["BTCBCH", 2, 0, 100], "id": 1}'`

`// Order list: depth`
`curl http://127.0.0.1:8080/ -d '{"method": "order.depth", "params": ["BTCBCH", 0, "0"], "id": 1}'`


`// inquire`
`curl http://127.0.0.1:8080/ -d '{"method": "order.pending", "params": [1, "BTCBCH", 0, 100], "id": 1}'`
`curl http://127.0.0.1:8080/ -d '{"method": "order.pending_detail", "params": ["BTCBCH", 0], "id": 1}'`
`// - all, limit 1`
`curl http://127.0.0.1:8080/ -d '{"method": "order.finished", "params": [1, "BTCBCH", 0, 0, 0, 1, 0], "id": 1}'`
`// - sell, limit 1`
`curl http://127.0.0.1:8080/ -d '{"method": "order.finished", "params": [1, "BTCBCH", 0, 0, 0, 1, 1], "id": 1}'`
`// - buy, limit 1`
`curl http://127.0.0.1:8080/ -d '{"method": "order.finished", "params": [1, "BTCBCH", 0, 0, 0, 1, 2], "id": 1}'`
`// - executed order details: order id 100`
`curl http://127.0.0.1:8080/ -d '{"method": "order.finished_detail", "params": [100], "id": 1}'`
`// - order details: order id 100, limit 1`
`curl http://127.0.0.1:8080/ -d '{"method": "order.deals", "params": [100, 0, 0], "id": 1}'`


`[Trade]`

`// place limit order`
`// - sell 10.1234 at 8000`
`curl http://127.0.0.1:8080/ -d '{"method": "order.put_limit", "params": [1, "BTCBCH", 1, "10.1234", "8000", "0.002", "0.001", "text"], "id": 1}'`
`// - buy 10 at 8000`
`curl http://127.0.0.1:8080/ -d '{"method": "order.put_limit", "params": [1, "BTCBCH", 2, "10", "8000", "0.002", "0.001", "text"], "id": 1}'`

`// place market order`
`// - sell`
`curl http://127.0.0.1:8080/ -d '{"method": "order.put_market", "params": [1, "BTCBCH", 1, "10.1234", "0.002", "text"], "id": 1}'`

`// cancel order: order id 100`
`curl http://127.0.0.1:8080/ -d '{"method": "order.cancel", "params": [1, "BTCBCH", 100], "id": 1}'`



`// Market`
`------------------------------------`

`curl http://127.0.0.1:8080/ -d '{"method": "market.list", "params": [], "id": 1}'`
`curl http://127.0.0.1:8080/ -d '{"method": "market.summary", "params": [], "id": 1}'`
`curl http://127.0.0.1:8080/ -d '{"method": "market.summary", "params": ["BTCBCH"], "id": 1}'`


`// Market price (last)`
`curl http://127.0.0.1:8080/ -d '{"method": "market.last", "params": ["BTCBCH"], "id": 1}'`

`// executed history`
`// - limit count: 100`
`curl http://127.0.0.1:8080/ -d '{"method": "market.deals", "params": ["BTCBCH", 100, 0], "id": 1}'`

`// user executed history`
`// - limit count: 100`
`curl http://127.0.0.1:8080/ -d '{"method": "market.user_deals", "params": [1, "BTCBCH", 0, 100], "id": 1}'`


`// Kline`
`curl http://127.0.0.1:8080/ -d '{"method": "market.kline", "params": ["BTCBCH", 1, 100, 1], "id": 1}'`


`// status`
`// - period (cycle period): 86400 for last 24 hours`
`curl http://127.0.0.1:8080/ -d '{"method": "market.status", "params": ["BTCBCH", 86400], "id": 1}'`


`// status today`
`curl http://127.0.0.1:8080/ -d '{"method": "market.status_today", "params": ["BTCBCH"], "id": 1}'`

`If you have any issues just contact at info@aneep.tech`