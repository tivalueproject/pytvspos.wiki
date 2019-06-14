# Start TV Python client
## Step 1: Prepare
Install Python and PIP in your machine. Both Python 2.7 and 3 are supported. In this instruction, we just use Python 3.6 as example.

```
$ sudo apt-get install python3.6 python3-dev
$ curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
$ python3 get-pip.py
```
Download tv python library source code from GitHub. And then install the required library.
```
$ git clone https://github.com/tivalueproject/pytvspos
$ pip3 install -r ./pytvspos/requirements.txt
```
## Step 2: Run
Create new screen and start up Python console
```
$ screen -S tv-client
$ python3
Python 3.6.0
[Clang 9.1.0 (clang-902.0.39.2)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```
First of all, import tv package and Account class
```
>>> import pytvspos as pv
>>> from pytvspos import Account
>>> from pytvspos import Wrapper
>>> import datetime
>>> import base58
```
We could create chain object like this:
```
>>> chain = pv.default_chain()
```
or
```
>>> m_wrapper = pv.create_api_wrapper('http://<full node ip>:9122')
>>> chain = pv.Chain(chain_name='mainnet', chain_id=';', address_version=29, api_wrapper= m_wrapper)
```
### Chain related statement
- Look up current block height of the chain:
````
>>> chain.height()
372258
````
- Look up the last block info of the chain:
````
>>> chain.lastblock()
{'transaction count': 1, 'height': 372258, 'TransactionMerkleRoot': 'HmacMGyYhmb9WitHoycfRmYc87KoCHTZzZ1JhTG9x9Tg', 'timestamp': 1560495272005632248, 'version': 1, 'SPOSConsensus': {'mintTime': 1560495272000000000, 'mintBalance': 2411680294651}, 'resourcePricingData': {'sequentialIO': 0, 'computation': 0, 'storage': 0, 'randomIO': 0, 'memory': 0}, 'transactions': [{'id': '6wHAHEkmQ1LcGEN5DuTf8kRYrRtZPGvX3uDTFC3BoYgm', 'status': 'Success', 'currentBlockHeight': 372258, 'timestamp': 1560495272005632248, 'feeCharged': 0, 'amount': 200000000, 'recipient': 'tvDwPE2G8xmLnZwXZ2KXJjrS5WUYEJ7tkhW', 'type': 5}], 'blocksize': 330, 'reference': 'oNzBM3B27J9mhvkhL6GwXXfq8WTyKEj3REbJu5H1LPXeNdV3d1xnNf5j6tG8JFnPGEnU2p3Gqtq2ReVQwBkiMXP', 'signature': '3eEPSVXFyzWvGSgBiNiCa3evz5uiYL3fJB8dTxGQF8JgZEgDrPUA6m641hMjxqdZ8cEvRpgtPMRWH8GZUHdosB7J', 'fee': 0, 'generator': 'tvDwPE2G8xmLnZwXZ2KXJjrS5WUYEJ7tkhW'}
````
- Look up a block info at n in the chain:
````
>>> n = 100
>>> chain.block(n)
{'version': 1, 'SPOSConsensus': {'mintBalance': 113366719770, 'mintTime': 1557647840000000000}, 'blocksize': 330, 'TransactionMerkleRoot': '2n5nvu7LjjBbMTiSpgpXytky1WJ74fiAJJFMEP3pHS7a', 'timestamp': 1557647839999496134, 'reference': 'uVapejLPEn5n9MyXfg2Ti9Ypjk8rhNyCWcriatMmxDQiWFfTGqu2gWPi8Wd7sNM91VeqMyr8gjUngLwTo9HRDPU', 'height': 100, 'fee': 0, 'signature': '5punZT2WstyRDKnQ6Ew988QCB3Cq2ge18kNjmemLmxZwVncPEqUdMR4dZAWBar7ShMsxsz2nDKMiGMT5gvjjYEyH', 'transactions': [{'status': 'Success', 'amount': 200000000, 'timestamp': 1557647839999496134, 'feeCharged': 0, 'currentBlockHeight': 100, 'recipient': 'tvE8faTiHTYsZirq1CkWmJGNn32mrkiuSJu', 'id': 'Fs4j6EB94gufFkqAq4gJdUVgJxjnAZSHJskin7gHCDrb', 'type': 5}], 'transaction count': 1, 'resourcePricingData': {'sequentialIO': 0, 'randomIO': 0, 'memory': 0, 'computation': 0, 'storage': 0}, 'generator': 'tvE8faTiHTYsZirq1CkWmJGNn32mrkiuSJu'}
````
- Get a transaction info by transacion id in the chain:
````
>>> tx_id = "J4gfYE9eJ6y1MsAfJDiiJqodiWfKRF8nxktRxrX42iHN"
>>> resp = chain.tx(tx_id)
>>> resp
{'timestamp': 1560495609758000000, 'feeCharged': 10000000, 'amount': 200000000, 'fee': 10000000, 'type': 2, 'height': 372303, 'recipient': 'tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b', 'status': 'Success', 'attachment': '4FteP9t8dCkdof42Ram6N', 'feeScale': 100, 'id': 'J4gfYE9eJ6y1MsAfJDiiJqodiWfKRF8nxktRxrX42iHN', 'proofs': [{'publicKey': 'BJRbGaaLg6tpmkCFoY72WvPMfzr6jw383sVBeFjDBS79', 'signature': '54UMsa2vttnwJimRJ7AScYGGNDcQ3sQXZf3iLL2RZ6NcdzJPQcmJQNjBsrEeb7DriMgZyMf3jJv9SNgx7CxDwuq8', 'proofType': 'Curve25519'}]}
````
- To show the transaction time from response,
````
>>> display_time = datetime.datetime.fromtimestamp(resp['timestamp'] // 1000000000)
>>> print("Time: {}".format(display_time))
Time: 2019-06-14 15:00:09
````
- The sender address is hidden in public key in proofs. To show the sender from response,
````
>>> sender_public_key = base58.b58decode(resp['proofs'][0]['publicKey'])
>>> sender_address = chain.public_key_to_address(sender_public_key)
>>> print("From: {}".format(sender_address))
tvBu4ZGF46wgSt7KtBPR1oZ7c35MVRXTS2x
````
- To show the recipient from response,
````
>>> print("To: {}".format(resp['recipient']))
tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b
````
- To show the amount from response,
````
>>> print("Amount: {}".format(resp['amount']))
Amount: 200000000
````
- To show the transaction fee from response,
````
>>> print("Transaction fee: {}".format(resp['fee']))
Transaction fee: 10000000
````
- Validate an address of the chain:
````
>>> addr = "tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b"
>>> chain.validate_address(addr)
True
>>> addr = "An invalid address"
>>> chain.validate_address(addr)
False
````
### Account related statement
- Create new account
````
>>> my_account = Account(chain=chain)
````
- Get account information
````
>>> my_account.get_info()
{'available': 0, 'height': 372450, 'publicKey': '3mfvY4Mz8W4kSQGDVBCWkvk8gZVUaX39ttxP5CDcjo5A', 'mintingAverage': 0, 'address': 'tvMAgrT7R1SJyYbGx6DEotNSFFT75YpSucJ', 'regular': 0, 'effective': 0}
````
The detail explain of reponse JSON is:
````
{
	'regular': 0, 		# regular balance
	'available': 0,  	# available balance (regular - leased out)
	'effective': 0,  	# effective balance (regular - leases out + leased in)
	'mintingAverage': 0,  # for minter used
	'height': 372450, 
	'publicKey': '3mfvY4Mz8W4kSQGDVBCWkvk8gZVUaX39ttxP5CDcjo5A', 
	'address': 'tvMAgrT7R1SJyYbGx6DEotNSFFT75YpSucJ'
}
````
Among of these balances, available is final balance which user could be used.

For security cosideration, the private key will not be shown in geranal account info. To get account private key, please use:
````
>>> my_account.privateKey
'G8VvdXqAgGNUmodHki5rUxXfpgVp26jbA4PnacytsmXf'
````
The account data is only stored in memory. It would be better to backup the private key into your database.
- Restore account by private key
````
>>> pk = "G8VvdXqAgGNUmodHki5rUxXfpgVp26jbA4PnacytsmXf"
>>> restore_account = Account(chain=chain, private_key=pk)
````
- Check full node is active or not
To ensure the payment could be sent to the chain, we could use check_node() method to check whether the full node is keeping update height. There is two ways to call this method.

The following method will check the full node is keeping update height or not. We suggest call this method in scheduled task.
````
>>> # Return True if the full node is OK. Otherwise, return False
>>> my_account.check_node()
True
````
The other method is check with reference full node. Not only check high, but also ensure no short-term fork. We suggest call this method before do important payment.
````
>>> # Return True if the full node is OK. Otherwise, return False
>>> my_account.check_node("http://<reference node ip>:9122")
False
````
- Send payment transaction
(The default transaction fee is 0.1 TV, which is minimum transaction fee. fee_scale should be 100.)
````
>>> # For example, the address of recipient is "tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b"
>>> recipient_address = "tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b"
>>> recipient = Account(chain=chain, address=recipient_address)
>>> # send payment (100000000 = 1 TV)
>>> resp = my_account.send_payment(recipient, amount=100000000)
>>> resp
{'type': 2, 'recipient': 'tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b', 'amount': 100000000, 'timestamp': 1560497249999667200, 'attachment': '', 'feeScale': 100, 'id': '9Yapc8M4ee8kXqUr7XuUsByDbXJLewP1ykSyYpFJAoLY', 'proofs': [{'publicKey': '3mfvY4Mz8W4kSQGDVBCWkvk8gZVUaX39ttxP5CDcjo5A', 'signature': '4i2speb13vNNLHyE1bES3eY6tNvvEs3TALpu9ipXduSRRWWUjJe1zoeEWkqkRPFyrVPf1jnZ3skQczuDw59cRTTL', 'proofType': 'Curve25519'}], 'fee': 10000000}
````
To show the transaction time from response,
````
>>> display_time = datetime.datetime.fromtimestamp(resp['timestamp'] // 1000000000)
>>> print("Time: {}".format(display_time))
Time: 2019-06-14 15:27:29
````
The sender address is hidden in public key in proofs. To show the sender from response,
````
>>> sender_public_key = base58.b58decode(resp['proofs'][0]['publicKey'])
>>> sender_address = ts_chain.public_key_to_address(sender_public_key)
>>> print("From: {}".format(sender_address))
tvBu4ZGF46wgSt7KtBPR1oZ7c35MVRXTS2x
````
To show the recipient from response,
````
>>> print("To: {}".format(resp['recipient']))
tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b
````
To show the amount from response,
````
>>> print("Amount: {}".format(resp['amount']))
Amount: 100000000
````
To show the transaction fee from response,
````
>>> print("Transaction fee: {}".format(resp['fee']))
Transaction fee: 10000000
````
- Confirm the transaction in Chain
Call check_tx method with transaction id to confirm. The confirmations should set to M * super_node_num + 1 (M = max accept waiting minutes since transaction sent). As the short-term fork case would be happened, some blocks have chance to be rolled back. So the greater confirmations you set, the less false confirm in chain case will be occurred. Currently, super node num is 15. So we suggest the confirmations set more than 15. For example, if you could wait 2 minutes to confirm a transaction, which just sent, in chain, then confirmations should be 2*15+1=31:
````
>>> tx_id = "9Yapc8M4ee8kXqUr7XuUsByDbXJLewP1ykSyYpFJAoLY"
>>> my_account.check_tx(tx_id, 31)
True
````
Get transation history
````
>>> # For example, we get last 10 transations and show payment transations only:
>>> limit = 10
>>> tx_filter = pv.setting.PAYMENT_TX_TYPE
>>> my_account.get_tx_history(limit, tx_filter)
[{'timestamp': 1560497249999667200, 'feeCharged': 10000000, 'amount': 100000000, 'fee': 10000000, 'type': 2, 'height': 372522, 'recipient': 'tvPEkbjdMwSynyFKLoVRQQepGX5hVDDiH3b', 'status': 'Success', 'attachment': '', 'feeScale': 100, 'id': '9Yapc8M4ee8kXqUr7XuUsByDbXJLewP1ykSyYpFJAoLY', 'proofs': [{'publicKey': '3mfvY4Mz8W4kSQGDVBCWkvk8gZVUaX39ttxP5CDcjo5A', 'signature': '4i2speb13vNNLHyE1bES3eY6tNvvEs3TALpu9ipXduSRRWWUjJe1zoeEWkqkRPFyrVPf1jnZ3skQczuDw59cRTTL', 'proofType': 'Curve25519'}]}, {'timestamp': 1560497220659000000, 'feeCharged': 10000000, 'amount': 100000000, 'fee': 10000000, 'type': 2, 'height': 372517, 'recipient': 'tvMAgrT7R1SJyYbGx6DEotNSFFT75YpSucJ', 'status': 'Success', 'attachment': '', 'feeScale': 100, 'id': 'FpFVzAZsWe7B8DPmVbwb7r8cThVqDC9pwwr23pY9MaMR', 'proofs': [{'publicKey': '3JsFt8rxSywtEegZKupa9f8PnXME3SW5m8LPDDveGbXP', 'signature': '435tUGYknHKy3mqggk7RdGHYe99EjWasPs6ATB6BdAyEzxhgNxw6THowZ4YBkj9brHZmmDRXaTce2BoyyNEWAx4B', 'proofType': 'Curve25519'}]}, {'timestamp': 1560497153444000000, 'feeCharged': 10000000, 'amount': 10000000, 'fee': 10000000, 'type': 2, 'height': 372508, 'recipient': 'tvMAgrT7R1SJyYbGx6DEotNSFFT75YpSucJ', 'status': 'Success', 'attachment': 'HXRC', 'feeScale': 100, 'id': '2FFYRYLewuhvT2jgkPCojUbxrVjXgtHyzC1EVTe6m7jJ', 'proofs': [{'publicKey': '3JsFt8rxSywtEegZKupa9f8PnXME3SW5m8LPDDveGbXP', 'signature': '3GZZ6srE74QV8o1wX4Wuq48HwXda2GutrPfi3q8ZLSyNePPtNQxpDtMT4sFhJ4395zSdRwMcMeEybnfcVdR44MxR', 'proofType': 'Curve25519'}]}]
````
To exit the Python console, press Ctrl + D or type "exit()"
````
>>> exit()
````
### Sample Code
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
To run it, save above python script to your disk, for example, "sample.py". Finally, execute the command
````
$ python3 sample.py
````