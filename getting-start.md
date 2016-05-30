# getting start

## Introduction

grma is a gunicorn-like Server for gRPC.

Here is an example how to run grma

```bash
run grma --port=50051 --cls=app:app --num=8 --daemon=1

```


### create your gRPC Application

You could simply implement a gRPC Echo Server. We put all code into `app.py`.

```python
# coding: utf-8

from grma.server.base import ServerBase
from grpc.beta import implementations
from concurrent.futures import ThreadPoolExecutor
import platform


class _R2d2ServiceImpl(r2d2_pb2.BetaR2d2ServiceServicer):
    def touch(self, request, context):
        hostname = platform.node()
        return response_common_pb2.TouchResponse(status= models_common_pb2.OK,
                                                 hostname=hostname)


class _Server(ServerBase):

    def __init__(self, pool_size, max_workers):
        """Init a r2d2 server instance"""
        pool = ThreadPoolExecutor(max_workers=max_workers)
        server = r2d2_pb2.beta_create_R2d2Service_server(
            _R2d2ServiceImpl(), pool=pool, pool_size=pool_size,
            default_timeout=30, maximum_timeout=60)
        self.server = server
        self.started = False

    def read(self, path):
        with open(path) as f:
            return f.read()

    def bind(self, host, port, private_key_path='', certificate_chain_path=''):
        if private_key_path and certificate_chain_path:
            private_key = self.read(private_key_path)
            certificate_chain = self.read(certificate_chain_path)
            credentials = implementations.ssl_server_credentials(
                [(private_key, certificate_chain)])
            r = self.server.add_secure_port('%s:%s' % (host, port), credentials)
        else:
            r = self.server.add_insecure_port('%s:%s' % (host, port))
        return r

    def start(self):
        """start server"""
        self.server.start()
        self.started = True
        try:
            while self.started:
                time.sleep(_ONE_DAY_IN_SECONDS)
        except KeyboardInterrupt:
            self.stop()

    def stop(self, grace=0):
        self.server.stop(grace=grace)
        self.started = False


app = _Server(pool_size=1, max_workers=10)   # this is the entry point of grma
```

You have to inherent `from grma.server.base import ServerBase` and implement `bind()`, `start()`, `stop()`.

### run with grma

```
~/Work/grma_example » grma --host=0.0.0.0 --port=50053 --cls=app:app --num=4 --daemon=0 --grace=4                                                                  killpanda@localhost

************************************

 ██████╗ ██████╗ ███╗   ███╗ █████╗
██╔════╝ ██╔══██╗████╗ ████║██╔══██╗
██║  ███╗██████╔╝██╔████╔██║███████║
██║   ██║██╔══██╗██║╚██╔╝██║██╔══██║
╚██████╔╝██║  ██║██║ ╚═╝ ██║██║  ██║
 ╚═════╝ ╚═╝  ╚═╝╚═╝     ╚═╝╚═╝  ╚═╝

         fire in the hole

************************************

[OK] Running grma 0.0.5
---------- CONFIG ----------
daemon	0
certificate
pid	None
private
port	50053
host	0.0.0.0
num	4
grace	4
cls	app:app
----------------------------
INFO:root:[OK] Master running pid: 3490
INFO:grma.worker:[OK] Worker running with pid: 3492
INFO:grma.worker:[OK] Worker running with pid: 3493
INFO:grma.worker:[OK] Worker running with pid: 3494
INFO:grma.worker:[OK] Worker running with pid: 3495
```


## usage

```
usage: grma [-h] [--host HOST] [--port PORT] [--private PRIVATE]
            [--certificate CERTIFICATE] --cls CLS [--num NUM] [--pid PID]
            [--daemon DAEMON]
```

`--host HOST`: an string for gRPC Server host

`--port PORT`: an integer for gRPC Server port

`--private PRIVATE`: a string of private key path

`--certificate CERTIFICATE`: a string of private certificate key path. if you specfic `private` and `certificate` in example above, gPRC app will normal create an encrypted connection between client and server.

`--cls CLS`: a string of gRPC server module [app:server]

`--num NUM`: a int of worker number. Each worker will be run as a process. In above example, grma will create 4 workers, and these worker's pids are 3492, 3493, 3494, 3495, respectively. If one worker dies accidentally, grma will start a new worker automatically.

`--pid PID`: specific pid file for grma. For example:

```
grma --host=0.0.0.0 --port=50053 --cls=app:app --num=4 --daemon=0 --grace=4 --pid=grma.pid
```


There will be a `grma.pid` file in current directory. Once grma ends, `.pid` file will be deleted.

`--daemon DAEMON`: run as daemon.

`--grace`: number of seconds for gRPC graceful shutdown.