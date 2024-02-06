# Initial Install


1. Download and install ignition from Download Ignition by Inductive Automation			 
2. Same process to upgrade ignition will recognize and do in place upgrade  
3. Default credentials are user:Admin password:password 
4. Required modules for app installation. 

 ![image](uploads/1f263760e3d81066f726afb9e7229406/image.png)
 
 
# File Configuration

- Locate the following file:
`C:\Program Files\Inductive Automation\Ignition\data\ignition.conf`

- Example file configured after original setup
[ignition.conf](uploads/6a92f59f6fd8d918b6536a81fe2384f7/ignition.conf)


- Recommended to increase memory allocation to following values in above file
```
# Initial Java Heap Size (in MB)`

wrapper.java.initmemory=4096
```

```
# Maximum Java Heap Size (in MB)` 

wrapper.java.maxmemory=8192
```


- Locate the following file:
`C:\Program Files\Inductive Automation\Ignition\lib\runtime\jre-win\conf\security\java.security` 

- Example file configured after original setup
[java.security](uploads/34b31ea667634325acd143de827e29b3/java.security)

- Enable ‘rsa_pkcs1_sha1, secp224r1’ by removing from disabled algos

```
jdk.tls.disabledAlgorithms=SSLv3, TLSv1, TLSv1.1, RC4, DES, MD5withRSA, \
DH keySize < 1024, EC keySize < 224, 3DES_EDE_CBC, anon, NULL
```
# Gateway setting configuration 

 ![image](uploads/6d0daeb7cd60881637561cb4e103e3df/image.png)

 ![image](uploads/b7aa779d4f36bd25d6ce618e2d4f54b9/image.png)

 