# GCP指令：

## 將檔案移到bucket

[cp指令](https://cloud.google.com/storage/docs/gsutil/commands/cp)

gsutil cp --help

gsutil -m cp -r /abc/def gs://somebucket/

意思是把/abc/def/目錄copy到gs://somebucket下

-m大量資料時，斷掉可以接著使用

-r包含目錄

/abc=＊/def=＊/可以讀到所有檔案

## gustil cat 
[gsutil cat](https://cloud.google.com/storage/docs/gsutil/commands/cat)

gsutil cat -r -800 gs://test/log/data.csv

顯示最後800個byte

## 由終端機連線到GCP主機(要有外部IP)
ssh -i ~/.ssh/my-ssh-key user01 or root@外部IP

連線進去之後再輸入密碼即可

#Hadoop：
[ Cluster web interfaces](https://cloud.google.com/dataproc/concepts/cluster-web-interfaces)

# GCP-Hadoop-TrackingUI

The way to use TrackingUI of Google Cloud Platform (for Mac OS X)

# Follow the steps from google pages

[Quickstart for Mac OS X](https://cloud.google.com/sdk/docs/quickstart-mac-os-x)

**1. Check version of python (Python 2.7)**

`python -V`

**2. Download the archive file:**

`Mac OS X (x86_64) or Mac OS X (x86)`

**3. Install :**

`./google-cloud-sdk/install.sh`

**4. init :**

`gcloud init`

**5. build ssh to the cluster :**

`gcloud compute ssh  --zone=<zone> --ssh-flag="-D 1080" --ssh-flag="-N" --ssh-flag="-n" <ClusterName-m>`

**6. Start a web page:**

`/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --proxy-server="socks5://localhost:1080" --host-resolver-rules="MAP * 0.0.0.0 , EXCLUDE localhost" --user-data-dir=/tmp/<ClusterName-m>`

**7. View TrackingUI:**

`http://<ClusterName-m>:8088`
