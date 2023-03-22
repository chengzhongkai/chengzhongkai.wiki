## make a link for file
`%cd /kaggle/working`
```
from IPython.display import FileLink
FileLink(r'j2.mp4')
```

## download form local jupyter
```py
import threading
import requests

def download(link, filelocation):
    r = requests.get(link, stream=True)
    with open(filelocation, 'wb') as f:
        for chunk in r.iter_content(1024):
            if chunk:
                f.write(chunk)

def createNewDownloadThread(link, filelocation):
    download_thread = threading.Thread(target=download, args=(link,filelocation))
    download_thread.start()
```
```py
URL = 'https://kkb-production.jupyter-proxy.kaggle.net/k/122948997/eyJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2IiwidHlwIjoiSldUIn0..mcUTRgOubRyHv8ZjjcqYrQ.jS3eFACz2w9TiUuRzUoLiYXYpylR2CE3sMCOJoZB8BbF2eFBMmLgWgzDXc1iNNlES_t4h344qAl8qjjopldVbBOdgaHEP3LI-fsEKGhCZF92YbQ5C1vb37BUCEWFmpoULPcvN-mfKFbnrH2gAE5o1sSPTX5w2p0mlZU7pWQo5PfVaI_OfNbh8uM7wPsWW-Sn7l2rThLdBhNOOdjkUV6OBA.hcH3vSBYv5RhG-tae6ShRw/proxy/files/j1.mp4'
OUTPUT = 'j1.mp4'
createNewDownloadThread(URL, OUTPUT)
```