From http://bigdatums.net/2016/09/17/copy-local-files-to-s3-aws-cli/

``` 
#copy my-file.txt to the to the "data" directory located in my-s3-bucket 
aws s3 cp my-file.txt s3://my-s3-bucket/data/
 
#copy all files in my-data-dir into the "data" directory located in my-s3-bucket 
aws s3 cp my-data-dir/ s3://my-s3-bucket/data/ --recursive

#example
aws s3 cp 20200627/ s3://cnas-re.uog.onepanel.io/raw-input/20200627/ --recursive

aws s3 sync 20200628/ s3://cnas-re.uog.onepanel.io/raw-input/20200628/

aws s3 cp s3://cnas-re.uog.onepanel.io/raw-input/raw_input_processed/20200625_115358_processed.mp4 .
```