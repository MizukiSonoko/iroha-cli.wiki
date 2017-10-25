**In now, not implemented! could you wait!!!**
  
  
## Make keypair
`iroha-ya-cli keygen [parameters]`  

### parameters 
- key_name
- account_name

### Finally
key pair as `{account_name}.pub/pri` is in current directory

## Make config 
`iroha-ya-cli init`

### Finally
`config.yml` is in current directory

## Send `Transaction` to Iroha
Generally usage is 
`iroha-ya-cli send <command> [parameters]`  
Example
```
iroha-ya-cli send CreateAsset --domain_id japan --precision 0 --asset_name yen
```



### CreateAsset  

iroha-ya-cli CreateAsset --domain_id japan --precision 0 --asset_name yen

### CreateAccount  

iroha-ya-cli CreateAccount --account_name mizuki --domain_id japan

### CreateDomain  

iroha-ya-cli CreateDomain --domain_name aizu
