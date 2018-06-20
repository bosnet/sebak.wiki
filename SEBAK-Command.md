To install `sebak` command, please check the [installation guide](SEBAK-Installation-Guide).

# Options
```sh
$ sebak
Usage:
  sebak [flags]
  sebak [command]

Available Commands:
  genesis     initialize new network
  help        Help about any command
  key         Keypair management
  node        Run sekbak node
  tls         Generate tls certificate and key file
  version     Print the version

Flags:
  -h, --help   help for sebak

Use "sebak [command] --help" for more information about a command.
```

# Commands
## Generate Keypair

With `key generate` you can generate new keypair.

```
$ sebak key generate
       Secret Seed: SCJNVYWXJX4COHWJRPSYXJU6FOI2ZJGDIBDTFHUMKQL6ZNGXOAGK2IZT
    Public Address: GDANB4X55ZATEO7DORBYNLRPQK2REHHGXPFDFI6KDEKZECR2NGEKDR5C
```

## `sebak genesis`

It will create new genesis account and it's block.

At first, you should generate new keypair for genesis account.
```sh
$ sebak key generate --short
SCAVYSGE44WRBXF3U3VU76ARHXFUGZPHXORLAH4TCFXJVACETT3PHDJU GDUGDDCHYCVOSHG6LI62OP7VQVBW65PMPKKLYL272RBO6QIYDTQTR6HN
```
and then, with new public address, `GDUGDDCHYCVOSHG6LI62OP7VQVBW65PMPKKLYL272RBO6QIYDTQTR6HN`, you can generate genesis block.
```
$ SEBAK genesis GDUGDDCHYCVOSHG6LI62OP7VQVBW65PMPKKLYL272RBO6QIYDTQTR6HN
```
By default, the balance of genesis account will be `1,000,000,000,000`(a hundred billion), of course you can change it with `--balance` option.

```
$ SEBAK genesis GDUGDDCHYCVOSHG6LI62OP7VQVBW65PMPKKLYL272RBO6QIYDTQTR6HN --balance 1,000,000,000,000.0000000
```

## `sebak tls`
SEBAK use HTTP2 protocol, so it needs SSL certificates. This command will generate self signed SSL certificate.

> You could also set your own SSL certificates manually.

```sh
$ sebak tls -h
Generate tls certificate and key file

Usage:
  ./sebak tls [flags]

Flags:
      --cert string     tls certificate file name (default "sebak.crt")
  -h, --help            help for tls
      --key string      tls key file name (default "sebak.key")
      --output string   tls output path (default ".")
```

## `sebak node`

This command will run the node and will join the network.

```sh
$ sebak node -h
Run sebak node

Usage:
  sebak node [flags]

Flags:
      --accept-threshold string   accept threshold (default "60")
      --endpoint string           endpoint uri to listen on (default "https://0.0.0.0:12345")
  -h, --help                      help for node
      --log-level string          log level, {crit, error, warn, info, debug} (default "info")
      --log-output string         set log output file
      --network-id string         network id
      --secret-seed string        secret seed of this node
      --sign-threshold string     sign threshold (default "60")
      --storage string            storage uri (default "file:///Users/jslee/go/src/boscoin.io/sebak/db")
      --tls-cert string           tls certificate file (default "sebak.crt")
      --tls-key string            tls key file (default "sebak.key")
      --validator validators      set validator: '<public address>,<endpoint url>,<alias>' or <public address>,<endpoint url>
      --verbose                   verbose
```

This is basic example.
```
$ sebak node \
    --network-id 'this-is-test-sebak-network' \
    --endpoint "https://localhost:12345" \
    --tls-key 'sebak.key' \
    --tls-cert 'sebak.crt' \
    --secret-seed SCN4NSV5SVHIZWUDJFT4Z5FFVHO3TFRTOIBQLHMNPAZJ37K5A2YFSCBM \
    --validator GBWCMWDUZK67YNUZ44UPNVFYZRSCCS4OLE6ORWD4ZLI2MVGY4KJDPHMO,https://localhost:12346 \
    --validator GCZG7MBKRSS6MJVZOALYBJB5C223FSZ43MDTPX2O4UGQTCXTHWBDNUB6,https://localhost:12347
```

This node will be accessed through `https://localhost:12345` and node have 2 another nodes(https://localhost:12346 and https://localhost:12347) as validator.

## `sebak version`

This command for print current version.
```sh
$ sebak version
0.1.0+proto
```
