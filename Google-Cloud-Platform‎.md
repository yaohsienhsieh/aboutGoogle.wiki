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