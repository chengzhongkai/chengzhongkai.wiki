## copy table v2 to v3
```py
TABLE_SRC="haccp_abnormal_notices"
TABLE_TAG = "assist-tools-HACCPAbnormalNoticeTable-KNXJEOY9XQGX"
items= read_table(TABLE_SRC)
print(len(items))

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(TABLE_TAG)
with table.batch_writer() as batch:
    for item in items:
        if item["abnormalState"]:
            item["abnormalState"] = item["abnormalState"].replace('Communi','通信').replace('tempAlert','高温').replace('tempLow','低温').replace('battery','電弱')
        else:
            item["abnormalState"] = ''
            
        batch.put_item(Item=item)
```