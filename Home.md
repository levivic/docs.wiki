<!---PACKAGE:OpenShift Origin--->
<!---DISTRO:RHEL 7.1:1.1.3--->

# Building OpenShift Origin

[OpenShift Origin V3](https://github.com/openshift/origin) is a distribution of Kubernetes optimized for continuous application development and multi-tenant deployment. The stable release of OpenShift Origin 1.1.3 has been built and tested on Linux on z Systems.  The following instructions can be used for RHEL 7.1 and RHEL 7.2.

### _**General Note:**_
i)  _When following the steps below please use a standard permission user unless otherwise specified._

## Building and Installing OpenShift Origin

### Step 1: Install the Dependencies

    sudo yum install git tar

### Step 2: Install Docker 1.8.2
See instructions [here](http://www.ibm.com/developerworks/linux/linux390/docker.html)
### Step 3: Install Go 1.5.2
See instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)

### Step 4: Build OpenShift Origin by following steps 1 through 9
See instructions [here](https://github.com/openshift/origin/blob/master/CONTRIBUTING.adoc#develop-locally-on-your-host) to develop locally on your host

####In summary:
     export GOPATH=$HOME/go
     export PATH=$PATH:$GOPATH/bin
     export OS_OUTPUT_GOPATH=1
     mkdir -p $GOPATH/src/github.com/openshift
     cd $GOPATH/src/github.com/openshift
     git clone https://github.com/openshift/origin.git
     cd origin
     git checkout tags/v1.1.3 -b v1.1.3
     cp $GOPATH/src/github.com/openshift/origin/Godeps/_workspace/src/github.com/boltdb/bolt/bolt_amd64.go $GOPATH/src/github.com/openshift/origin/Godeps/_workspace/src/github.com/boltdb/bolt/bolt_s390x.go
     make clean build

Above steps will generate OpenShift Origin executable in the directory specified in the instructions.  You are now ready to use OpenShift Origin.

### Step 5: Build required Docker images
In order for OpenShift Origin to work you must generate Docker images of core components.

 i) Build base RHEL image - see [details](http://containerz.blogspot.ca/2015/03/creating-base-images.html#more)

 ii) Modify dockerfiles and scripts, following the patch file attachment 22366

a) The scripts need to be modified: 

     $GOPATH/src/github.com/openshift/origin/hack/build-images.sh
     $GOPATH/src/github.com/openshift/origin/hack/common.sh
     $GOPATH/src/github.com/openshift/origin/hack/extract-release.sh
     $GOPATH/src/github.com/openshift/origin/images/router/haproxy/reload-haproxy

b) The docker files need to be changed: 

     $GOPATH/src/github.com/openshift/origin/images/base/Dockerfile
     $GOPATH/src/github.com/openshift/origin/images/builder/docker/custom-docker-builder/Dockerfile
     $GOPATH/src/github.com/openshift/origin/images/node/Dockerfile
     $GOPATH/src/github.com/openshift/origin/images/openvswitch/Dockerfile
     $GOPATH/src/github.com/openshift/origin/images/release/Dockerfile
     $GOPATH/src/github.com/openshift/origin/images/router/haproxy-base/Dockerfile
     $GOPATH/src/github.com/openshift/origin/images/router/haproxy/Dockerfile

 iii) Copy your pre-built go folder in to $GOPATH/src/github.com/openshift/origin/images/release

 iv) Build images and release

  Note that if you want to build your own release, you have to git commit all changes back to your git server so that no dirty version remains

    cd $GOPATH/src/github.com/openshift/origin/
    hack/build-base-images.sh
    make release
  
 v) Build OpenShift [origin-metrics](https://github.com/openshift/origin-metrics) images for Auto-scaling

a) Git clone origin-metrics in a directory of your choosing: git clone https://github.com/openshift/origin-metrics.git

b) Create [wildfly](https://hub.docker.com/r/jboss/wildfly/) images required by origin-metrics. You will also need to build dependent Docker images for wildfly

c) Modify Cassandra Dockerfile to include Linux on Z system changes. You will need to integrate Cassandra changes as per [Apache Cassandra 2.2.3](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Cassandra-2.2.3)

d) Modify Heapster Dockerfile to include Linux on Z system changes. Add the following line after 'git checkout $HEAPSTER_COMMIT &&':

    cp ./Godeps/_workspace/src/github.com/boltdb/bolt/bolt_amd64.go ./Godeps/_workspace/src/github.com/boltdb/bolt/bolt_s390x.go && \

e) Run hack/build-images.sh to create origin-metrics images

  
### Step 6: Run Unit tests

    TEST_KUBE=1 hack/test-go.sh

Note: there is one failing test case regarding the oidc token, but this is not specific to s390x. 

### Step 7: Run Integration tests

    hack/test-integration.sh

Note: there could be some errors happening regarding to token and router services. The token issue is because of the token generation latency, which can be avoided by manually inserting sleeping function. The router issues is believed to be fixed in the newer version of OpenShift (v1.1.4).
    
## Reference
https://github.com/openshift/origin
