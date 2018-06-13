Sebak is the next BOScoin Tokennet with [ISAAC consensus protocol](https://boscoin.io/article/introduction-of-isaac-consensus-protocol-for-bosnet/). ISAAC is based on FBA(Federated Byzantine Agreement) consensus protocol. The basic idea of ISAAC and FBA is so simple, the small groups of node can make agreement and entire connected groups can reach the same agreement results with small group. The small group, we call it `quorum` and entire group will is union of quorums. For more information about ISAAC and FBA, you can see [ISAAC consensus protocol for BOSNet](https://boscoin.io/article/introduction-of-isaac-consensus-protocol-for-bosnet/) and [The Stellar Consensus Protocol: A Federated Model for Internet-level Consensus](https://www.stellar.org/papers/stellar-consensus-protocol.pdf).

> For Korean developers, we have the [Korean transacted version](https://github.com/bosnet/papers/blob/master/The-Stellar-Consensus-Protocol/The-Stellar-Consensus-Protocol.md).

# Deploy Network

To deploy the sebak network, the basic steps will be like this,

1. Compose network
1. Generate genesis block
1. Deploy each node

If you already deployed network, the generating genesis block should be skipped.

## How To Compose Network

As we introduced, to compose network is making the small group of nodes, *quorum* and it will be first step. There are several rules to make *quorum*.

* One *quorum* should have 4 or more nodes at least, but for testing 3 nodes can be possible
* If you have several *quorums*, each *quorum* must have same nodes with the other nodes. If you have 2 quourum and each quourm has these nodes;

    - quorum #0: node0, node1, node2, **node3**, **node4**
    - quorum #1: **node3**, **node4**, node5, node6, node7

As you can see, "quorum #0" and "quorum #1" have same nodes, "node3", "node4", these composition of *quorum*, we call, *quorum intersection* and the common nodes is *quorum intersected nodes*. Without *quorum* intersection, the network can not make agreement. In this page, we will introduce the example for one *quorum* and 3 nodes.

## Generate Genesis Block

> Simply to say, blockchain is the chains of block and the genesis block is the first block of entire blocks.

Before generating genesis block, you must make the keypair for genesis block.

> Keypair of sebak has 2 important concepts. *secret seed* and *public address*. As name says, *public address* will be used to represent your account, so you can send and receive payments to the *public address*. The *secret seed* is such like private key. If you open your account, you can use it. This could not be shared with others, so keep it safe.

sebak can make keypair, *secret seed* and *public address*.
```sh
$ sebak key generate
       Secret Seed: SCN4NSV5SVHIZWUDJFT4Z5FFVHO3TFRTOIBQLHMNPAZJ37K5A2YFSCBM
    Public Address: GALQG5SCKCPXUG4ODPMFZJGZ6XBVJTLAJFR7OJKJOJVARA7M4H5SGSOG
```

The *public address* will be for genesis block and it"s account. Now you can generate genesis block like this.

```sh
$ sebak genesis GALQG5SCKCPXUG4ODPMFZJGZ6XBVJTLAJFR7OJKJOJVARA7M4H5SGSOG
successfully created genesis block
```
> You can also check the usage of `sebak key generate` in [SEBAK Command](SEBAK Command#sebak-genesis).

You must generate genesis block in every nodes

## Deploying Node

> You don"t need high performance machine for deploying sebak, but your nodes should be on the very fast network environment.

### Nodes and Keys

* Nodes

| node | endpoint | validators |
| -- | -- | -- |
| *n0* | https://<span></span>localhost:12345 | *n1 n2* |
| *n1* | https://<span></span>localhost:12346 | *n0 n2* |
| *n2* | https://<span></span>localhost:12347 | *n0 n1* |

* Keys

| node | *secret seed* | *public address* |
| -- | -- | -- |
| *n0* | `SCN4NSV5SVHIZWUDJFT4Z5FFVHO3TFRTOIBQLHMNPAZJ37K5A2YFSCBM` | `GBNUTWSM4FRSEULVMHZF7NFQWIBGEDF5X5OHXFOZJB6SH5MIEDEJEJ2F` |
| *n1* | `SBGJDQ2J4PIYU7JVGKIBLNF6X3DOEVW3I4W2T77M2B47X2MPSUNXZ7T7` | `GBWCMWDUZK67YNUZ44UPNVFYZRSCCS4OLE6ORWD4ZLI2MVGY4KJDPHMO` |
| *n2* | `SDQKKG2MBSAXVLUE5JFNM7MXQ7MV7WPRIEOS7U7KLWFDKYDKXTLSSRTC` | `GCZG7MBKRSS6MJVZOALYBJB5C223FSZ43MDTPX2O4UGQTCXTHWBDNUB6` |


### Running

> To run sebak, you need SSL certificates for HTTP2 protocol. To create self-signed SSL certificates, see [Generating a self-signed certificate using OpenSSL](https://www.ibm.com/support/knowledgecenter/en/SSWHYP_4.0.0/com.ibm.apimgmt.cmc.doc/task_apionprem_gernerate_self_signed_openSSL.html).

After successfully creating genesis block and your own SSL certificates, run *n0*:

```sh
$ sebak node \
    --network-id "this-is-test-sebak-network" \
    --endpoint "https://localhost:12345" \
    --tls-key "sebak.key" \
    --tls-cert "sebak.crt" \
    --storage "file:///tmp/db-n0" \
    --secret-seed SCN4NSV5SVHIZWUDJFT4Z5FFVHO3TFRTOIBQLHMNPAZJ37K5A2YFSCBM \
    --validator "GDPQ2LBYP3RL3O675H2N5IEYM6PRJNUA5QFMKXIHGTKEB5KS5T3KHFA2,https://localhost:12346" \
    --validator "GCZG7MBKRSS6MJVZOALYBJB5C223FSZ43MDTPX2O4UGQTCXTHWBDNUB6,https://localhost:12347"
    --log-level debug \
```

and *n1*
```sh
$ sebak node \
    --network-id "this-is-test-sebak-network" \
    --endpoint "https://localhost:12346" \
    --tls-key "sebak.key" \
    --tls-cert "sebak.crt" \
    --storage "file:///tmp/db-n1" \
    --secret-seed SBGJDQ2J4PIYU7JVGKIBLNF6X3DOEVW3I4W2T77M2B47X2MPSUNXZ7T7 \
    --validator "GBNUTWSM4FRSEULVMHZF7NFQWIBGEDF5X5OHXFOZJB6SH5MIEDEJEJ2F,https://localhost:12345" \
    --validator "GCZG7MBKRSS6MJVZOALYBJB5C223FSZ43MDTPX2O4UGQTCXTHWBDNUB6,https://localhost:12347"
    --log-level debug \
```

and *n2*
```sh
$ sebak node \
    --network-id "this-is-test-sebak-network" \
    --endpoint "https://localhost:12347" \
    --tls-key "sebak.key" \
    --tls-cert "sebak.crt" \
    --storage "file:///tmp/db-n2" \
    --secret-seed SDQKKG2MBSAXVLUE5JFNM7MXQ7MV7WPRIEOS7U7KLWFDKYDKXTLSSRTC \
    --validator "GBNUTWSM4FRSEULVMHZF7NFQWIBGEDF5X5OHXFOZJB6SH5MIEDEJEJ2F,https://localhost:12345" \
    --validator "GDPQ2LBYP3RL3O675H2N5IEYM6PRJNUA5QFMKXIHGTKEB5KS5T3KHFA2,https://localhost:12346"
    --log-level debug \
```

If nodes successfully launched, each node will connect each other and will be ready to get consensus.

# Spinning Network using Docker

To spawn a simple network, we prepared to deploy using docker.

First build the docker image:
```sh
docker build . -t sebak
# The build process creates a rather large image, which is regenarated every time
# To clean up all orphaned images, you can run the following command
docker rmi -f $(docker images -f "dangling=true" -q)
```

Then you can spawn 3 nodes using the following commands:

```sh
docker run --net host --rm -it --env-file=docker/node1.env sebak
docker run --net host --rm -it --env-file=docker/node2.env sebak
docker run --net host --rm -it --env-file=docker/node3.env sebak
```