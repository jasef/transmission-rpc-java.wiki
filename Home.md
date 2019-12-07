# Currently Known Issues
* 401 Error results in NPE thrown from `RpcClient#putSessionHeader(HttpResponse)`. This should throw a specific exception, probably in `RpcClient#setup()`