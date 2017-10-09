## message 类别
- Pex message:
``` go
    msgTypeRequest = byte(0x01)
    msgTypeAddrs   = byte(0x02)
```
- 链上message:
``` go
    msgTypeBlockRequest       = byte(0x10)
    msgTypeBlockResponse      = byte(0x11)
    msgTypeStatusResponse     = byte(0x20)
    msgTypeStatusRequest      = byte(0x21)
    msgTypeTransactionRequest = byte(0x30)
```
message 解析函数：
``` go
func DecodeMessage(bz []byte) (msgType byte, msg ***Message, err error) {
 // 二进制数据的第一个字节（bz[0]）就是msgType
}
```