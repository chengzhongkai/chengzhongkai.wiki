## list all users in Slack
```py
# https://api.slack.com/methods/users.list#examples
import requests
import json

token = "Bearer xoxb-1249033412453-3193781674710-51iCuquDHhftbJ6O30G8nfjUe"
headers = {
    "Authorization": token,
}
api = {'url':'https://slack.com/api/users.list',
       'mothed':'get'}

users =[]
params={}
response = requests.get(
    api['url'], headers=headers,params=params
)
json_obj = json.loads(response.text)
users.extend(json_obj['members'])
print(len(users),end='')
cursor = json_obj.get('response_metadata',{}).get('next_cursor','')

while len(cursor)>0:
    params={'cursor': cursor}
    response = requests.get(api['url'], headers=headers,params=params)
    json_obj = json.loads(response.text)
    cursor = json_obj.get('response_metadata',{}).get('next_cursor','')
    users.extend(json_obj['members'])
    print('*',end='')
print(len(users))

# find user
filter = 'cheng'
for u in users:
    if filter in u['name'] or filter in u.get('real_name',''):
        print(u['id'],u['name'],u.get('real_name',''))

```


# Lists all channels in a Slack team.

```py
import requests
import json

token = "Bearer xoxb-1249033412453-3193781674710-51iCuquDHhftbJ6O30G8nfjUe"
headers = {
    "Authorization": token,
}
api = {'url':'https://slack.com/api/conversations.list',
       'mothed':'get'}

channels =[]
params={}
response = requests.get(
    api['url'], headers=headers,params=params
)
json_obj = json.loads(response.text)
channels.extend(json_obj['channels'])
print(len(channels),end='')
cursor = json_obj.get('response_metadata',{}).get('next_cursor','')

while len(cursor)>0:
    params={'cursor': cursor}
    response = requests.get(api['url'], headers=headers,params=params)
    json_obj = json.loads(response.text)
    cursor = json_obj.get('response_metadata',{}).get('next_cursor','')
    channels.extend(json_obj['channels'])
    print('*',end='')
print(len(channels))

# find channel
filter = 'haccp'
for channel in channels:
    if filter in channel['name'] or filter in channel.get('name_normalized',''):
        print(channel['id'],channel['name'],channel.get('name_normalized',''))

```

# send message
```py
# conversations.open
# chat.postMessage

# 通知機能の作成
# 1対1のDM以外にもチャンネルや複数人DMなどメッセージの送り先は選択可能です
# 直接 chat.postMessage にユーザIDを渡してメッセージを送ることもできますが、APIの仕様を見ると非推奨のようなので、DM用のチャンネルIDを特定してからメッセージを送る作りにしました
# 1) conversations.openにSlackのユーザIDを渡すことでDMのチャンネルIDが取得できま
#       ※一度もDMしていない場合は新規でチャンネルIDが作成され、そのIDが戻されます
# 2) chat.postMessageに1で取得したチャンネルIDを渡すことで該当のユーザーにメッセージを送れます

import requests
import json

token = "Bearer xoxb-1249033412453-3193781674710-51iCuquDHhftbJ6O30G8nfjUe"
headers = {
    "Authorization": token,
}
api = {'url':'https://slack.com/api/conversations.open',
       'mothed':'post'}


params={'users':'U02634AD9GE'} #U02634AD9GE zhongkai_cheng 程忠凱
response = requests.post(
    api['url'], headers=headers,params=params
)
json_obj = json.loads(response.text)
channel_id = json_obj.get('channel',{}).get('id','')
print(channel_id)
if len(channel_id)>0:
    print('to send msg')
    url = 'https://slack.com/api/chat.postMessage'
    params={'channel':channel_id,'text':'text for test'}
    response = requests.post(url, headers=headers,params=params)
    print(response.text)
```