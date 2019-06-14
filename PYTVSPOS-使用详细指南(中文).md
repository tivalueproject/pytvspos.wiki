# 启动TVSPOS Python客户端
## 第一步: 准备
在您的主机上安装Python和PIP，本项目支持在Python 2.7和3上运行。本文档以Python 3.6为例。
````
$ sudo apt-get install python3.6 python3-dev
$ curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
$ python3 get-pip.py
````
在GitHub上下载tvspos python库的源代码。然后安装项目所需的依赖库。
````
$ git clone https://github.com/tivalueproject/pytvspos
$ pip3 install -r ./pytvspos/requirements.txt
````
## 第二步: 运行
建立一个新screen，然后启动Python控制台：
````
$ screen -S tv-client
$ python3
Python 3.6.0
[Clang 9.1.0 (clang-902.0.39.2)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> 
````
首先，我们导入需要的包和类
````
>>> import pytvspos as pv
>>> from pytvspos import Account
>>> from pytvspos import Wrapper
>>> import datetime
>>> import base58
````
然后我们创建一个chain（链）对象：
````
>>> chain = pv.default_chain()
````
或者
````
>>> m_wrapper = pv.create_api_wrapper('http://<full node ip>:9122')
>>> chain = pv.Chain(chain_name='mainnet', chain_id=';', address_version=29, api_wrapper= m_wrapper)
````
### 链相关的函数
- 查询当前链上的区块高度：
````
>>> chain.height()
372258
````
- 查询当前链上最后一个区块的信息：
````
>>> chain.lastblock()
{'transaction count': 1, 'height': 372258, 'TransactionMerkleRoot': 'HmacMGyYhmb9WitHoycfRmYc87KoCHTZzZ1JhTG9x9Tg', 'timestamp': 1560495272005632248, 'version': 1, 'SPOSConsensus': {'mintTime': 1560495272000000000, 'mintBalance': 2411680294651}, 'resourcePricingData': {'sequentialIO': 0, 'computation': 0, 'storage': 0, 'randomIO': 0, 'memory': 0}, 'transactions': [{'id': '6wHAHEkmQ1LcGEN5DuTf8kRYrRtZPGvX3uDTFC3BoYgm', 'status': 'Success', 'currentBlockHeight': 372258, 'timestamp': 1560495272005632248, 'feeCharged': 0, 'amount': 200000000, 'recipient': 'tvDwPE2G8xmLnZwXZ2KXJjrS5WUYEJ7tkhW', 'type': 5}], 'blocksize': 330, 'reference': 'oNzBM3B27J9mhvkhL6GwXXfq8WTyKEj3REbJu5H1LPXeNdV3d1xnNf5j6tG8JFnPGEnU2p3Gqtq2ReVQwBkiMXP', 'signature': '3eEPSVXFyzWvGSgBiNiCa3evz5uiYL3fJB8dTxGQF8JgZEgDrPUA6m641hMjxqdZ8cEvRpgtPMRWH8GZUHdosB7J', 'fee': 0, 'generator': 'tvDwPE2G8xmLnZwXZ2KXJjrS5WUYEJ7tkhW'}
````
- 查询当前链上某一个高度的区块信息：
````
>>> n = 100
>>> chain.block(n)
{'version': 1, 'SPOSConsensus': {'mintBalance': 113366719770, 'mintTime': 1557647840000000000}, 'blocksize': 330, 'TransactionMerkleRoot': '2n5nvu7LjjBbMTiSpgpXytky1WJ74fiAJJFMEP3pHS7a', 'timestamp': 1557647839999496134, 'reference': 'uVapejLPEn5n9MyXfg2Ti9Ypjk8rhNyCWcriatMmxDQiWFfTGqu2gWPi8Wd7sNM91VeqMyr8gjUngLwTo9HRDPU', 'height': 100, 'fee': 0, 'signature': '5punZT2WstyRDKnQ6Ew988QCB3Cq2ge18kNjmemLmxZwVncPEqUdMR4dZAWBar7ShMsxsz2nDKMiGMT5gvjjYEyH', 'transactions': [{'status': 'Success', 'amount': 200000000, 'timestamp': 1557647839999496134, 'feeCharged': 0, 'currentBlockHeight': 100, 'recipient': 'tvE8faTiHTYsZirq1CkWmJGNn32mrkiuSJu', 'id': 'Fs4j6EB94gufFkqAq4gJdUVgJxjnAZSHJskin7gHCDrb', 'type': 5}], 'transaction count': 1, 'resourcePricingData': {'sequentialIO': 0, 'randomIO': 0, 'memory': 0, 'computation': 0, 'storage': 0}, 'generator': 'tvE8faTiHTYsZirq1CkWmJGNn32mrkiuSJu'}
````
- 用交易ID查询当前链上的交易信息：
````
>>> tx_id = "J4gfYE9eJ6y1MsAfJDiiJqodiWfKRF8nxktRxrX42iHN"
>>> resp = chain.tx(tx_id)
>>> resp
{'timestamp': 1560495609758000000, 'feeCharged': 10000000, 'amount': 200000000, 'fee': 10000000, 'type': 2, 'height': 372303, 'recipient': 'tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b', 'status': 'Success', 'attachment': '4FteP9t8dCkdof42Ram6N', 'feeScale': 100, 'id': 'J4gfYE9eJ6y1MsAfJDiiJqodiWfKRF8nxktRxrX42iHN', 'proofs': [{'publicKey': 'BJRbGaaLg6tpmkCFoY72WvPMfzr6jw383sVBeFjDBS79', 'signature': '54UMsa2vttnwJimRJ7AScYGGNDcQ3sQXZf3iLL2RZ6NcdzJPQcmJQNjBsrEeb7DriMgZyMf3jJv9SNgx7CxDwuq8', 'proofType': 'Curve25519'}]}
````
将返回的交易时间转化成常规显示时间的办法：
````
>>> display_time = datetime.datetime.fromtimestamp(resp['timestamp'] // 1000000000)
>>> print("Time: {}".format(display_time))
Time: 2019-06-14 15:00:09
````
发送者的地址其实是隐藏在proofs里的public key的，如果需要转换成地址：
````
>>> sender_public_key = base58.b58decode(resp['proofs'][0]['publicKey'])
>>> sender_address = ts_chain.public_key_to_address(sender_public_key)
>>> print("From: {}".format(sender_address))
tvBu4ZGF46wgSt7KtBPR1oZ7c35MVRXTS2x
````
从返回结果中获取接受者的地址：
````
>>> print("To: {}".format(resp['recipient']))
tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b
````
从返回结果中获取交易额
````
>>> print("Amount: {}".format(resp['amount']))
Amount: 200000000
````
从返回结果中获取交易手续费
````
>>> print("Transaction fee: {}".format(resp['fee']))
Transaction fee: 10000000
````
- 验证地址是否在链上合法：
````
>>> addr = "tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b"
>>> chain.validate_address(addr)
True
>>> addr = "An invalid address"
>>> chain.validate_address(addr)
False
````
### 钱包账号相关的函数
- 创建一个钱包账号
````
>>> my_account = Account(chain=chain)
````
- 获取钱包账号的信息
````
>>> my_account.get_info()
{'available': 0, 'height': 372450, 'publicKey': '3mfvY4Mz8W4kSQGDVBCWkvk8gZVUaX39ttxP5CDcjo5A', 'mintingAverage': 0, 'address': 'tvMAgrT7R1SJyYbGx6DEotNSFFT75YpSucJ', 'regular': 0, 'effective': 0}
````
以下具体解释一下返回结果：
````
{
	'regular': 0, 		# 常规余额
	'available': 0,  	# 可用余额 (常规余额 - 借出的钱)
	'effective': 0,  	# 有效余额 (常规余额 - 借出的钱 + 借入的钱)
	'mintingAverage': 0,    # 竞选超级节点挖矿用的计算值
	'height': 372450, 
	'publicKey': '3mfvY4Mz8W4kSQGDVBCWkvk8gZVUaX39ttxP5CDcjo5A', 
	'address': 'tvMAgrT7R1SJyYbGx6DEotNSFFT75YpSucJ'
}
````
其中，available 是我们最终可用的余额。

出于安全考虑，钱包的私钥不会出现在常规的钱包信息中。如需查询钱包私钥，可用这样使用：
````
>>> my_account.privateKey
'G8VvdXqAgGNUmodHki5rUxXfpgVp26jbA4PnacytsmXf'
````
这些钱包数据只会保存在内存里，所以对于创建的钱包，钱包私钥最好保存备份到您的数据库中。
- 通过私钥恢复钱包
````
>>> pk = "G8VvdXqAgGNUmodHki5rUxXfpgVp26jbA4PnacytsmXf"
>>> restore_account = Account(chain=chain, private_key=pk)
````
- 检查全节点是否正常运转
为了保证发出去的交易能广播到全网，我们用check_node()方法来检查全节点是否运转正常，正常连通主网情况下全节点的区块高度是不断增加的。检查全节点有两种方法调用。

下面这种调用方法会检查全节点的区块高度是否不断增加。这种检查方法建议放在定期任务中定时对自己的全节点进行检查。
````
>>> # 如果节点正常，返回 True；否则返回 False。
>>> my_account.check_node()
True
````
另一个方法是用参考节点来对比验证自己的全节点是否正常。这样的好处不仅是检查高度，同时也会确保没有短暂的分叉发生。这种检查建议在做关键交易前进行以确保交易能广播到全网。
````
>>> # 如果节点正常，返回 True；否则返回 False。
>>> my_account.check_node("http://<reference node ip>:9122")
False
````
- 发送交易请求
（默认的交易费是0.1 TV，这个交易费也是最小的交易费用。fee_scale目前必须是固定值100）
````
>>> # For example, the address of recipient is "tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b"
>>> recipient_address = "tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b"
>>> recipient = Account(chain=chain, address=recipient_address)
>>> # send payment (100000000 = 1 TV)
>>> resp = my_account.send_payment(recipient, amount=100000000)
>>> resp
{'type': 2, 'recipient': 'tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b', 'amount': 100000000, 'timestamp': 1560497249999667200, 'attachment': '', 'feeScale': 100, 'id': '9Yapc8M4ee8kXqUr7XuUsByDbXJLewP1ykSyYpFJAoLY', 'proofs': [{'publicKey': '3mfvY4Mz8W4kSQGDVBCWkvk8gZVUaX39ttxP5CDcjo5A', 'signature': '4i2speb13vNNLHyE1bES3eY6tNvvEs3TALpu9ipXduSRRWWUjJe1zoeEWkqkRPFyrVPf1jnZ3skQczuDw59cRTTL', 'proofType': 'Curve25519'}], 'fee': 10000000}
````
从返回结果中获取交易时间
````
>>> display_time = datetime.datetime.fromtimestamp(resp['timestamp'] // 1000000000)
>>> print("Time: {}".format(display_time))
Time: 2019-06-14 15:27:29
````
发送者的地址其实是隐藏在proofs里的public key的，如果需要转换成发送者地址：
````
>>> sender_public_key = base58.b58decode(resp['proofs'][0]['publicKey'])
>>> sender_address = ts_chain.public_key_to_address(sender_public_key)
>>> print("From: {}".format(sender_address))
tvBu4ZGF46wgSt7KtBPR1oZ7c35MVRXTS2x
````
从返回结果中获取接受者的地址：
````
>>> print("To: {}".format(resp['recipient']))
tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b
````
从返回结果中获取交易额：
````
>>> print("Amount: {}".format(resp['amount']))
Amount: 100000000
````
从返回结果中获取交易费：
````
>>> print("Transaction fee: {}".format(resp['fee']))
Transaction fee: 10000000
````
- 确认交易记录已经上链
根据交易ID调用 check_tx() 方法可以用来确认记录是否已经在链上。confirmations变量应该设置为M * 超级节点数量 + 1 (M是当交易发送后为确保交易在链上可以等待的最大分钟)。因为可能有超级节点出块慢导致的短期分叉的情况，有些区块可能会被撤回。所以理论上如果填的confirmations值越大，则被误确认的交易发生概率就越小。目前全网有15个超级节点，所以我们建议confirmations最好大于15。例如，为了确认刚发送完的交易在链上您可以等待2分钟，那么confirmations值应该设为 2*15+1=31 :
````
>>> tx_id = "9Yapc8M4ee8kXqUr7XuUsByDbXJLewP1ykSyYpFJAoLY"
>>> my_account.check_tx(tx_id, 31)
True
````
- 获取交易历史
````
>>> # For example, we get last 10 transations and show payment transations only:
>>> limit = 10
>>> tx_filter = pv.setting.PAYMENT_TX_TYPE
>>> my_account.get_tx_history(limit, tx_filter)
[{'timestamp': 1560497249999667200, 'feeCharged': 10000000, 'amount': 100000000, 'fee': 10000000, 'type': 2, 'height': 372522, 'recipient': 'tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b', 'status': 'Success', 'attachment': '', 'feeScale': 100, 'id': '9Yapc8M4ee8kXqUr7XuUsByDbXJLewP1ykSyYpFJAoLY', 'proofs': [{'publicKey': '3mfvY4Mz8W4kSQGDVBCWkvk8gZVUaX39ttxP5CDcjo5A', 'signature': '4i2speb13vNNLHyE1bES3eY6tNvvEs3TALpu9ipXduSRRWWUjJe1zoeEWkqkRPFyrVPf1jnZ3skQczuDw59cRTTL', 'proofType': 'Curve25519'}]}, {'timestamp': 1560497220659000000, 'feeCharged': 10000000, 'amount': 100000000, 'fee': 10000000, 'type': 2, 'height': 372517, 'recipient': 'tvMAgrT7R1SJyYbGx6DEotNSFFT75YpSucJ', 'status': 'Success', 'attachment': '', 'feeScale': 100, 'id': 'FpFVzAZsWe7B8DPmVbwb7r8cThVqDC9pwwr23pY9MaMR', 'proofs': [{'publicKey': '3JsFt8rxSywtEegZKupa9f8PnXME3SW5m8LPDDveGbXP', 'signature': '435tUGYknHKy3mqggk7RdGHYe99EjWasPs6ATB6BdAyEzxhgNxw6THowZ4YBkj9brHZmmDRXaTce2BoyyNEWAx4B', 'proofType': 'Curve25519'}]}, {'timestamp': 1560497153444000000, 'feeCharged': 10000000, 'amount': 10000000, 'fee': 10000000, 'type': 2, 'height': 372508, 'recipient': 'tvMAgrT7R1SJyYbGx6DEotNSFFT75YpSucJ', 'status': 'Success', 'attachment': 'HXRC', 'feeScale': 100, 'id': '2FFYRYLewuhvT2jgkPCojUbxrVjXgtHyzC1EVTe6m7jJ', 'proofs': [{'publicKey': '3JsFt8rxSywtEegZKupa9f8PnXME3SW5m8LPDDveGbXP', 'signature': '3GZZ6srE74QV8o1wX4Wuq48HwXda2GutrPfi3q8ZLSyNePPtNQxpDtMT4sFhJ4395zSdRwMcMeEybnfcVdR44MxR', 'proofType': 'Curve25519'}]}]
````
如需退出Python控制台，按Ctrl + D或者输入 "exit()"
````
>>> exit()
````
### 代码范例
````
import base58
import datetime
import pytvspos as pv
from pytvspos import Account
from pytvspos.error import *


def test_payment():
    # set chain
    ts_chain = pv.testnet_chain()

    # get block height
    try:
        height = ts_chain.height()
        print("The current block height of the chain: {}".format(height))
    except NetworkException as ex:
        # Handle Network issue here
        print("Failed to get block height: {}".format(ex))
        return False

    # create / restore account
    try:
        # retrieve account by private key
        private_key = "XXXXXXXXXX"
        my_account = Account(chain=ts_chain, private_key=private_key)
        # create recipient with address
        recipient_address = "XXXXXXXXXXXXXXXXX"
        recipient = Account(chain=ts_chain, address=recipient_address)
    except InvalidParameterException as ex:
        # Handle Invalid Parameter issue here
        print("Invalid Parameter: {}".format(ex))
        return False
    except InvalidAddressException as ex:
        # Handle Invalid Address issue here
        print("Invalid Address: {}".format(ex))
        return False

    # send payment (100000000 = 1 TV)
    try:
        print("========Do payment transaction===========")
        resp = my_account.send_payment(recipient, amount=100000000)
        print("Payment TX result: {}".format(resp))
        print("Transaction ID: {}".format(resp['id']))
        display_time = datetime.datetime.fromtimestamp(resp['timestamp'] // 1000000000)
        print("Time: {}".format(display_time))
        sender_public_key = base58.b58decode(resp['proofs'][0]['publicKey'])
        sender_address = ts_chain.public_key_to_address(sender_public_key)
        print("From: {}".format(sender_address))
        print("To: {}".format(resp['recipient']))
        print("Amount: {}".format(resp['amount']))
        print("Transaction fee: {}".format(resp['fee']))
    except InvalidParameterException as ex:
        # Handle Invalid Parameter issue here
        print("Invalid Parameter: {}".format(ex))
        return False
    except MissingPrivateKeyException:
        # Handle Missing Private Key issue here
        print("No private key for `my_account`")
        return False
    except InvalidAddressException as ex:
        # Handle Invalid Address issue here
        print("Invalid Address: {}".format(ex))
        return False
    except InsufficientBalanceException:
        # Handle Insufficient Balance issue here
        print("Insufficient Balance.")
        return False
    except NetworkException as ex:
        # Handle Network issue here
        print("Failed to get HTTP response: {}".format(ex))
        return False

    # check payment history
    try:
        print("========Check payment history===========")
        history = my_account.get_tx_history(10)
        print("Payment history: {}".format(history))
        for record in history:
            sender_public_key = base58.b58decode(resp['proofs'][0]['publicKey'])
            sender_address = ts_chain.public_key_to_address(sender_public_key)
            if sender_address == my_account.address:
                print("####### Send #######")

            else:
                print("####### Received #######")
            print("From: {}".format(sender_address))
            print("To: {}".format(record['recipient']))
            print("Transaction ID: {}".format(record['id']))
            display_time = datetime.datetime.fromtimestamp(resp['timestamp'] // 1000000000)
            print("Time: {}".format(display_time))
            print("Amount: {}".format(record['amount']))
            print("Transaction fee: {}".format(record['fee']))
    except InvalidParameterException as ex:
        # Handle Invalid Parameter issue here
        print("Invalid Parameter: {}".format(ex))
        return False
    except MissingAddressException:
        # Handle Address issue here
        print("No address for `my_account`")
        return False
    except NetworkException as ex:
        # Handle Network issue here
        print("Failed to get HTTP response: {}".format(ex))
        return False
    return True


if __name__ == "__main__":
    test_payment()
````
将文件保存到里的硬盘，例如命名为"sample.py"，然后这样运行
````
$ python3 sample.py
````