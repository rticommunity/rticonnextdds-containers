Welcome to _RTI® Routing Service_, an _RTI Connext®_ out-of-the-box solution that allows developers to rapidly scale and integrate real-time systems that are disparate or geographically dispersed. It scales _RTI Connext_ applications across domains, LANs, and WANs, including firewall and NAT traversal.

For additional information on _RTI Routing Service_, refer to the [RTI documentation](https://community.rti.com/static/documentation/connext-dds/7.7.0/doc/manuals/connext_dds_professional/services/routing_service/index.html).

## Releases

The documentation on this page applies to the _Routing Service_ Docker image with the `latest` tag, which refers to the most recent image released by RTI. To confirm the _Connext_ release that corresponds to the `latest` tag, or to review the other _Connext_ releases that support the _Routing Service_ image, go to https://hub.docker.com/r/rticom/routing-service/tags.

For documentation on previous releases of the _Routing Service_ image, refer to the https://github.com/rticommunity/rticonnextdds-containers repository.

# Using the Routing Service container image

Running _Routing Service_ on Docker is as simple as running the `docker run` command:

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        --name=routing_service \
        rticom/routing-service:latest \
        -cfgName DomainBridgingLAN
```

This command starts _Routing Service_ with a sample configuration that routes all _Topic_ samples over UDPv4 from domain 0 to domain 1 using reliable QoS policy. In addition, the administration is enabled on domain 3 and monitoring on domain 2.

To run _Routing Service_, you will need an RTI license file. Bind-mount your license from the host by using the following command-line parameter:

```
-v $PWD/your/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat
```

The _Routing Service_ container image uses the following user and group:

- User: rtiuser (1010)
- Group: rtigroup (1010)

The _Routing Service_ container image uses the following working directory:

- `/home/rtiuser/rti_workspace/7.7.0/user_config/routing_service`

## Built-in configuration

Use the following command to retrieve the _Routing Service_ built-in configuration file:

```
docker cp routing_service:/opt/rti.com/rti_connext_dds-7.7.0/resource/xml/RTI_ROUTING_SERVICE.xml .
```

The built-in configuration supports the following execution modes:

| Configuration Name | Network | Description                                                                                                          |
| ------------------ | ------- | -------------------------------------------------------------------------------------------------------------------- |
| DomainBridgingLAN  | LAN     | Routes all reliable _Topics_ from one input domain to an output domain and the other way around using UDPv4 or SHMEM |
| RelayWAN           | WAN     | Routes reliable _Topics_ between endpoints behind NATs using _Real-Time WAN Transport_                               |

In LAN mode, _Routing Service_ uses _UDPv4_ and _SHMEM_ transports to route the data between the different domains that run on the same LAN where the service runs.

In WAN mode, _Routing Service_ uses the _RTI Real-Time WAN Transport_ to route the data from between the different domains that run on a WAN. For example, _Routing Service_ may run in an AWS instance while the
_Connext_ applications may run on-premise.

To run the WAN mode, you will need a license for the _RTI Real-Time WAN Transport_ in addition to a license for _Routing Service_.

To select an execution mode, pass the `-cfgName` parameter with the desired configuration name. For example:

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        --name=routing_service \
        rticom/routing-service:latest \
        -cfgName RelayWAN
```

When running the Docker container, there are several parameters you can set using environment variables:

**General Parameters**

```
-e ADMINISTRATION_DOMAIN=<The domain ID Routing Service uses for the administration channel. default: 3>
-e MONITORING_DOMAIN=<The domain ID Routing Service uses for the monitoring channel. default: 2>
```

**LAN Parameters**

```
-e FIRST_DATA_DOMAIN=<The first domain ID in which Routing Service receives and send data from Connext applications. default: 0>
-e SECOND_DATA_DOMAIN=<The second domain ID in which Routing Service receives and send data from Connext applications. default: 1>
```

**WAN Parameters**

```
-e RWT_PUBLIC_ADDRESS=<The public address in which Routing Service is listening. default: localhost>
-e ADMINISTRATION_RWT_PUBLIC_PORT=<The public port in which Routing Service is listening for administration data. default: 30001>
-e MONITORING_RWT_PUBLIC_PORT=<The public port in which Routing Service is listening for monitoring data. default: 30002>
-e DATA_DOMAIN=<The domain ID in which Routing Service receives and send data from Connext applications. default: 1>
-e DATA_RWT_PUBLIC_PORT=<The public port in which Routing Service is listening for DDS data. default: 30003>
```

## Custom configuration

To provide your own configuration, follow these steps when running the container:

- bind-mount your configuration file (for example, MyRoutingService.xml) from the host
  into the following location in the Docker container:
  `/home/rtiuser/rti_workspace/7.7.0/user_config/routing_service/USER_ROUTING_SERVICE.xml`
- select the _Routing Service_ configuration in the configuration file by adding the `-cfgName`
  parameter with the name of your selected configuration

For example:

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        -v $PWD/MyRoutingService.xml:/home/rtiuser/rti_workspace/7.7.0/user_config/routing_service/USER_ROUTING_SERVICE.xml \
        --name=routing_service \
        rticom/routing-service:latest \
        -cfgName MyRoutingService
```

## Command-line parameters

To provide your command-line parameters to _Routing Service_, add
them to the end of the `docker run` command. For example:

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        -v $PWD/MyRoutingService.xml:/home/rtiuser/rti_workspace/7.7.0/user_config/routing_service/USER_ROUTING_SERVICE.xml \
        --name=routing_service \
        rticom/routing-service:latest \
        -cfgName MyRoutingService \
        -verbosity WARN
```

The above example runs _Routing Service_ with the verbosity level set to WARN.

To see the list of allowed parameters, use the `-h` parameter:

```
docker run --rm -t rticom/routing-service:latest -h
```

## Network configuration

The previous examples use the `--network host` parameter to run the containers in the host network. The host network is the most straightforward way to run the containers because it allows the containers to communicate with each other and with the host machine. However, the host network is not available on all platforms and has different levels of support depending on the operating system.

If you want to run the containers in a custom network isolated from the host network, you can create a custom network using `docker network create` and run the containers in that network. See the [Docker networking overview documentation](https://docs.docker.com/network/) for more information on Docker networks.

If you want to make the containers accessible from outside the Docker environment without using the host network, the recommendation is to use _RTI Real-Time WAN Transport_ and expose the necessary UDP ports using the `-p` option. For more information on _RTI Real-Time WAN Transport_, refer to the [User’s Manual](https://community.rti.com/static/documentation/connext-dds/7.7.0/doc/manuals/connext_dds_professional/users_manual/users_manual/PartRealtimeWAN.htm). For more information on the `-p` option, refer to the [Docker running containers documentation](https://docs.docker.com/engine/reference/run/#expose-incoming-ports).

This image provides a built-in configuration for _RTI Real-Time WAN Transport_ called _RelayWAN_. You can also provide additional configurations for the _RTI Real-Time WAN Transport_ by using your own configuration file.

## Release Notes

Release notes for RTI _Connext_ products are available on the RTI Community Portal at https://community.rti.com/documentation. 

- For patch release notes, contact [RTI support](https://www.rti.com/support) or check the [RTI Community](https://community.rti.com/documentation) for a Release Notes Supplement. 
- Supplements for security patches, for the latest _Connext_ LTS release, are also available on [RTI Community](https://community.rti.com/documentation). 
- For Docker image release notes, check [RTI’s Github containers repository](https://github.com/rticommunity/rticonnextdds-containers).

## License

RTI® Routing Service is licensed under the following supplemental license terms and the Software License Agreement accompanying RTI Connext® Professional (https://www.rti.com/free-trial/terms).

This image uses Ubuntu as the base image, and your usage must comply with the applicable license terms found [here](https://hub.docker.com/_/ubuntu).

You can find the Software Bill of Materials (SBOM) third-party information in SPDX format in the `/user/local/share/sbom/` directory.

Additional third party information can be found at https://community.rti.com/documentation#doc_third_party.

Use the following command to retrieve the _RTI_License_Agreement_LM.pdf_ built-in file:

```
docker cp routing_service:/opt/rti.com/rti_connext_dds-7.7.0/RTI_License_Agreement_LM.pdf .
```

## How to get a license file

An RTI license file is always required to run Routing Service in a Docker container.

### Existing customers

If you are an RTI customer, and you need an RTI Connext license file, contact [RTI support](https://www.rti.com/support).

### Evaluators

If you are not an RTI customer, visit https://www.rti.com/free-trial/connext to get an RTI Connext free trial for release 7.7.0 or higher. With the free trial you will receive a limited time license file that contains an activation key for RTI Connext Professional, RTI Security Plugins, RTI Real-Time WAN Transport, and RTI Cloud Discovery Service.

To get a free trial license for earlier releases, contact evaluations@rti.com.

### RTI Supplemental License

This RTI Supplemental License ("Supplemental License") is for the accompanying RTI container image ("Container Image"). Real-Time Innovations, Inc. ("RTI") licenses the Container Image to you only if you agree to comply with all of the terms and conditions of this Supplemental License.

The Container Image may only be used with a validly licensed copy of RTI Connext software (the "Host Software") licensed from RTI (the agreement pursuant to which you licensed the Host Software is the "Host License Agreement").

You may not use the Container Image if you do not have a current Host License Agreement. Certain restrictions and additional terms may apply, which are described herein. If any terms or conditions in this Supplemental License conflict with the Host License Agreement, then this Supplemental License shall govern solely with respect to the Container Image. BY ACCEPTING THIS SUPPLEMENTAL LICENSE OR USING THE CONTAINER IMAGE, YOU AGREE TO ALL OF THE TERMS AND CONDITIONS IN THIS SUPPLEMENTAL LICENSE ON BEHALF OF YOURSELF AND THE ENTITY THAT LICENSED THE HOST SOFTWARE UNDER THE HOST LICENSE AGREEMENT. IF YOU DO NOT AGREE WITH THE TERMS AND CONDITIONS OF THIS SUPPLEMENTAL LICENSE, OR YOU DO NOT HAVE THE AUTHORITY TO BIND THE ENTITY THAT LICENSED THE HOST SOFTWARE UNDER THE HOST LICENSE AGREEMENT TO THIS SUPPLEMENTAL LICENSE, YOU MAY NOT USE THE CONTAINER IMAGE.

**Host License Agreement.** The Host License Agreement applies to your use of the Container Image and any application you create using, or in which you incorporate, the Container Image.

**Use Rights.** The Container Image may be used only in connection with configuring, testing, and using the Host Software. Notwithstanding RTI’s provision, and your use, of the Container Image, you are solely responsible for, and bear the entire risk of: (a) configuring the Host Software for your application, and (b) the performance or non-performance of your application. Updates to the Host Software may not update the Container Image. RTI is not obligated to provide any updates or support for the Container Image.

**Restrictions.** You may not remove this Supplemental License document file from the Container Image. You may not reverse engineer, decompile, or disassemble the Container Image, or attempt to do so, except and only to the extent required by third party licensing terms governing the use of certain open-source components that may be included with the software. Additional restrictions in the Host License Agreement may apply.

**Disclaimer of Warranties.** The Container Image is provided to you on an "AS IS" basis, and RTI disclaims, to the maximum extent permitted by applicable law, all express and implied representations, warranties and guarantees, including without limitation, the implied warranties of merchantability, fitness for a particular purpose, satisfactory quality, and non-infringement of third party rights.

**Feedback.** Any suggestions or ideas you provide to RTI regarding the Container Image (collectively, "Feedback"), may be used and exploited in any and every way by RTI (including without limitation, by granting sublicenses), on a non-exclusive, perpetual, irrevocable, transferable, and worldwide basis, without any compensation, without any obligation to report on such use, and without any other restriction or obligation to you.

**Limitation of Liability.** TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, IN NO EVENT WILL RTI BE LIABLE TO YOU FOR ANY DIRECT, INDIRECT, SPECIAL, INCIDENTAL, EXEMPLARY OR PUNITIVE OR CONSEQUENTIAL DAMAGES OF ANY KIND, OR FOR LOST PROFITS, LOST DATA, LOST REPUTATION, OR COST OF COVER, REGARDLESS OF THE FORM OF ACTION WHETHER IN CONTRACT, TORT (INCLUDING WITHOUT LIMITATION, NEGLIGENCE), STRICT PRODUCT LIABILITY OR OTHERWISE, WHETHER ARISING OUT OF OR RELATING TO THE USE OR INABILITY TO USE THE CONTAINER IMAGE, EVEN IF RTI HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

**OSS.** Certain items of independent, third-party code may be included within the software in the Container Image that are subject to the GNU General Public License ("GPL") or other open source licenses (such third-party code collectively, "Open Source Software" or "OSS"). Such Open Source Software is licensed under the terms and conditions of the license that accompanies such Open Source Software (the "OSS Terms"). Nothing herein or in the Host License Agreement limits your rights under, or grants you rights that supersede, the OSS Terms applicable to the corresponding Open Source Software. In particular, nothing herein restricts your right to copy, modify, and distribute such Open Source Software that is subject to the terms of the GPL. The OSS Terms and OSS required notices are provided in the [License](#license) section of this document. By accepting the Supplemental License, you are also accepting the OSS Terms for the corresponding Open Source Software. If you do not agree to any provision of the OSS Terms for the corresponding Open Source Software, you should not download or use this Container Image.

**General.** This Supplemental License constitutes the entire agreement between the parties pertaining to the subject matter hereof, and supersedes any and all written or oral agreements previously existing between the parties with respect to the subject matter hereof. Any additional or different terms in any purchase order from You are deemed material and expressly rejected by RTI. You agree that this Agreement will not be construed against RTI by virtue of having drafted them.
