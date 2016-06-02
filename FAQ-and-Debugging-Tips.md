# Frequently Asked Questions (FAQ) and Debugging Tips

## Debugging Tips
1. Make sure you're using the latest images for your chosen distribution.  

## Install
1. My services won't start.

Make sure you're using the latest images for your chosen distribution. 

## RADOS Gateway
1. The `radosgw-admin` client is failing to find the keyring or connect to the storage provider.

The admin client needs to be run from the monitor nodes where the administrative key is located.  Install the `ceph-radosgw` package on one of the monitor nodes and run the `radosgw-admin` client there.