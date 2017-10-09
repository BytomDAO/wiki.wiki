## message 类别
- Pex message:
``` go
    msgTypeRequest = byte(0x01)
    type pexRequestMessage struct {
    }
    msgTypeAddrs   = byte(0x02)
    type pexAddrsMessage struct {
         Addrs []*NetAddress
    }
```
- 链上message:
``` go
    msgTypeBlockRequest       = byte(0x10)
    type bcBlockRequestMessage struct {
         Height uint64
    }

    msgTypeBlockResponse      = byte(0x11)
    type bcBlockResponseMessage struct {
          RawBlock []byte
    }
    // RawBlock 是legacy.Block的序列化

    msgTypeStatusResponse     = byte(0x20)
    type bcStatusResponseMessage struct {
          Height uint64
    }

    msgTypeStatusRequest      = byte(0x21)
    type bcStatusRequestMessage struct {
          Height uint64
    }

    msgTypeTransactionRequest = byte(0x30)
    type bcTransactionMessage struct {
          RawTx []byte
    }
    // rawtx 是legacy.Tx的序列化
    rawTx, err := tx.TxData.MarshalText()
```
message 解析函数：
``` go
func DecodeMessage(bz []byte) (msgType byte, msg ***Message, err error) {
 // 二进制数据的第一个字节（bz[0]）就是msgType
}
```