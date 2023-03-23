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

## sensor cnt for running
```py
TABLE_SENSOR_SETTING ="haccp_sensorSettings"
sensors= read_prod_table(TABLE_SENSOR_SETTING)
print('sensors:',len(sensors))

TABLE_SENSOR_LASTDATA ="haccp_deviceLastData"
datas= read_prod_table(TABLE_SENSOR_LASTDATA)
print('datas:',len(datas))

sensors_dic = {f'{i["deviceId"]}_{i["slotNo"]}':"" for i in sensors}
data_dic = {f'{i["deviceId"]}_{i["slotNo"]}':"" for i in datas}

has_data ={}

for s in sensors_dic:
    if s in data_dic:
        has_data[s]=1

print('has data in settings:', len(has_data))
```

## ref opt
```py
companies = read_prod_table('companies', opt={
            "ProjectionExpression": "id,#name",
            "ExpressionAttributeNames": {"#name": "name"},
        })
```