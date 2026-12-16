Welcome to _RTI® Persistence Service_, an _RTI Connext®_ application designed to persist DDS _Topic_ data. It ensures that data produced by a _DataWriter_ can survive beyond the lifetime of the _DataWriter_ itself, making it available to late-joining _DataReaders_ that require data with TRANSIENT or PERSISTENT durability.

For additional information on _RTI Persistence Service_, refer to the
[RTI documentation](https://community.rti.com/static/documentation/connext-dds/7.7.0/doc/manuals/connext_dds_professional/users_manual/users_manual/PartPersistence.htm).

## Releases

The documentation on this page applies to the _Persistence Service_ Docker image with the `latest` tag, which refers to the most recent image released by RTI. To confirm the _Connext_ release that corresponds to the `latest` tag, or to review the other _Connext_ releases that support the _Persistence Service_ image, go to https://hub.docker.com/r/rticom/persistence-service/tags.

For documentation on previous releases of the _Persistence Service_ image, refer to the https://github.com/rticommunity/rticonnextdds-containers repository.

## Using the Persistence Service container image

Running _Persistence Service_ on Docker is as simple as running the `docker run` command:

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        --name=persistence_service \
        rticom/persistence-service:latest \
        -cfgName default
```

This command starts _Persistence Service_ with an example configuration that persists in memory all _Topics_ in domain 0 published by _DataWriters_ with TRANSIENT durability.

To run _Persistence Service_, you will need an RTI license file. Bind-mount your license from the host by using the following command-line parameter:

```
-v $PWD/your/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat
```

The _Persistence Service_ container image uses the following user and group:

- User: rtiuser (UID 1010)
- Group: rtigroup (GID 1010)

The _Persistence Service_ container image uses the following working directory:

- `/home/rtiuser/rti_workspace/7.7.0/user_config/persistence_service`

## Built-in configuration

Use the following command to retrieve the _Persistence Service_ built-in configuration file:

```
docker cp persistence_service:/opt/rti.com/rti_connext_dds-7.7.0/resource/xml/RTI_PERSISTENCE_SERVICE.xml .
```

The built-in configuration supports the following execution modes:

| Configuration Name | Description                                                                                     |
| ------------------ | ----------------------------------------------------------------------------------------------- |
| default            | Persists in memory all _Topics_ published by _DataWriters_ with TRANSIENT durability.           |
| defaultDisk        | Persists in the file system all _Topics_ published by _DataWriters_ with PERSISTENT durability. |

To select an execution mode, pass the `-cfgName` parameter with the desired configuration name. For example:

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        --name=persistence_service \
        rticom/persistence-service:latest \
        -cfgName defaultDisk
```

When running the Docker container built-in configurations, there are several parameters you can set using environment variables:

**General Parameters**

```
-e ADMINISTRATION_DOMAIN=<The domain ID Persistence Service uses for administration. default: 0>
-e DATA_DOMAIN=<The domain ID Persistence Service uses for the user data. default: 0>
-e STORAGE_DIRECTORY=<The folder where the database file(s) are going to be generated. default: /home/rtiuser/rti_workspace/7.7.0/database>
```

### Database files storage with defaultDisk using default storage directory

The `defaultDisk` configuration stores the database files in `/home/rtiuser/rti_workspace/7.7.0/database`. Without additional configuration parameters, the files created in this directory are not persisted across container restarts.

To persist data across container restarts, you have two options:

- bind-mount a directory from the host to the database directory
- create a managed volume and mount it to the database directory

The second option is recommended for persisting the database files across container restarts. While bind mounts are dependent on the directory structure and OS of the host machine, volumes are completely managed by Docker; volumes also have much higher performance than bind mounts.

**Volume example (Linux OS)**

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        --mount type=volume,source=persistence_service_database,target=/home/rtiuser/rti_workspace/7.7.0/database \
        --name=persistence_service \
        rticom/persistence-service:latest \
        -cfgName defaultDisk
```

It is not necessary to create the volume `persistence_service_database`. Docker creates it automatically when running the container if it does not already exist.

**Bind-mount example**

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        -v $PWD/persistence_service_database:/home/rtiuser/rti_workspace/7.7.0/database \
        --name=persistence_service \
        rticom/persistence-service:latest \
        -cfgName defaultDisk
```

**Important**: The directory `persistence_service_database` must exist in the host machine, and the user running the container (UID 1010, GID 1010) must have read and write permissions to it.

### Database files storage with defaultDisk using non-default storage directory

You can change the directory where the database files are stored in the container by setting the `STORAGE_DIRECTORY` environment variable.

**Volume example (Linux OS)**

1. Create a managed volume:

   ```
   docker volume create persistence_service_database
   ```

2. Change the permissions of the volume mount point to the user and group used by the container:

   ```
   docker volume inspect persistence_service_database
   ```

You will see the mount point in the Mountpoint field. For example:

```json
[
  {
    "CreatedAt": "2024-05-11T23:56:27-07:00",
    "Driver": "local",
    "Labels": null,
    "Mountpoint": "/var/lib/docker/volumes/persistence_service_database/_data",
    "Name": "persistence_service_database",
    "Options": null,
    "Scope": "local"
  }
]
```

Then you can change the permissions of the mount point to the user and group used by the container:

```shell
sudo chown -R 1010:1010 /var/lib/docker/volumes/persistence_service_database/_data
```

3. Run the container:

   ```
   docker run -dt \
           --network host \
           -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
           --mount type=volume,source=persistence_service_database,target=/home/rtiuser/database \
           -e STORAGE_DIRECTORY=/home/rtiuser/database \
           --name=persistence_service \
           rticom/persistence-service:latest \
           -cfgName defaultDisk
   ```

**Bind-mount example**

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        -v $PWD/persistence_service_database:/home/rtiuser/database \
        -e STORAGE_DIRECTORY=/home/rtiuser/database \
        --name=persistence_service \
        rticom/persistence-service:latest \
        -cfgName defaultDisk
```

**Note:** The directory `persistence_service_database` must exist in the host machine, and the user running the container (UID 1010, GID 1010) must have read and write permissions to it.

## Custom configuration

To provide your own configuration, follow these steps when running the container:

- bind-mount your configuration file (for example, MyPersistenceService.xml) from the host into the following location in the Docker container:
  `/home/rtiuser/rti_workspace/7.7.0/user_config/persistence_service/USER_PERSISTENCE_SERVICE.xml`
- select the _Persistence Service_ configuration in the configuration file by adding the `-cfgName`
  parameter with the name of your selected configuration

For example:

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        -v $PWD/MyPersistenceService.xml:/home/rtiuser/rti_workspace/7.7.0/user_config/persistence_service/USER_PERSISTENCE_SERVICE.xml \
        --name=persistence_service \
        rticom/persistence-service:latest \
        -cfgName MyPersistenceService
```

## Command-line parameters

To provide your command-line parameters to _Persistence Service_, add them to the end of the `docker run` command. For example:

```
docker run -dt \
        --network host \
        -v $PWD/rti_license.dat:/opt/rti.com/rti_connext_dds-7.7.0/rti_license.dat \
        -v $PWD/MyPersistenceService.xml:/home/rtiuser/rti_workspace/7.7.0/user_config/persistence_service/USER_PERSISTENCE_SERVICE.xml \
        --name=persistence_service \
        rticom/persistence-service:latest \
        -cfgName MyPersistenceService \
        -verbosity 2
```

The above example runs _Persistence Service_ with the verbosity level set to WARNING at the service level.

To see the list of allowed parameters, use the `-h` parameter:

```
docker run --rm -t rticom/recording-service:latest -h
```

## Network configuration

The previous examples use the `--network host` parameter to run the containers in the host network. The host network is the most straightforward way to run the containers because it allows the containers to communicate with each other and with the host machine. However, the host network is not available on all platforms and has different levels of support depending on the operating system.

If you want to run the containers in a custom network isolated from the host network, you can create a custom network using `docker network create` and run the containers in that network. See the [Docker networking overview documentation](https://docs.docker.com/network/) for more information on Docker networks.

If you want to make the containers accessible from outside the Docker environment without using the host network, the recommendation is to use *RTI Real-Time WAN Transpor*t and expose the necessary UDP ports using the `-p` option. For more information on _RTI Real-Time WAN Transport_, refer to the [User’s Manual](https://community.rti.com/static/documentation/connext-dds/7.7.0/doc/manuals/connext_dds_professional/users_manual/users_manual/PartRealtimeWAN.htm). For more information on the `-p` option, refer to the [Docker running containers documentation](https://docs.docker.com/engine/reference/run/#expose-incoming-ports).

This image does not provide built-in configuration for _RTI Real-Time WAN Transport_. If you want to use it, you will need to provide your own configuration file.

## Verifying a running Persistence Service

_Persistence Service_ includes an optional HTTP health check server that enables external monitoring systems to verify that the service is running and responsive. This feature is especially valuable in containerized and cloud-native deployments.

The health check server is a lightweight HTTP server that listens on a configurable port and responds to any HTTP request with an HTTP 200 OK status. This simple mechanism allows container orchestrators (such as Kubernetes), load balancers, and monitoring tools to detect whether _Persistence Service_ is running and responsive.

You can configure health probes to use the health check endpoint. For example, in a Kubernetes deployment:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: persistence-service
spec:
  containers:
  - name: rtipersistenceservice
    image: rticom/persistence-service:latest
    args: ["-cfgName", "defaultDisk", "-healthCheckPort", "9000"]
    ports:
    - containerPort: 9000
      name: health
    livenessProbe:
      httpGet:
        path: /
        port: health
      initialDelaySeconds: 10
      periodSeconds: 30
    readinessProbe:
      httpGet:
        path: /
        port: health
      initialDelaySeconds: 5
      periodSeconds: 10
```

This configuration ensures that Kubernetes can automatically detect and restart the _Persistence Service_ pod if it becomes unresponsive.

## Release Notes

Release notes for RTI _Connext_ products are available on the RTI Community Portal at https://community.rti.com/documentation. 

- For patch release notes, contact [RTI support](https://www.rti.com/support) or check the [RTI Community](https://community.rti.com/documentation) for a Release Notes Supplement. 
- Supplements for security patches, for the latest _Connext_ LTS release, are also available on [RTI Community](https://community.rti.com/documentation). 
- For Docker image release notes, check [RTI’s Github containers repository](https://github.com/rticommunity/rticonnextdds-containers).

## License

RTI® Persistence Service is licensed under the following supplemental license terms and the Software License Agreement accompanying RTI Connext® Professional (https://www.rti.com/free-trial/terms).

This image uses Ubuntu as the base image, and your usage must comply with the applicable license terms found [here](https://hub.docker.com/_/ubuntu).

You can find the Software Bill of Materials (SBOM) third-party information in SPDX format in the `/user/local/share/sbom/` directory.

Additional third party information can be found at https://community.rti.com/documentation#doc_third_party.

Use the following command to retrieve the _RTI_License_Agreement_LM.pdf_ built-in file:

```
docker cp persistence_service:/opt/rti.com/rti_connext_dds-7.7.0/RTI_License_Agreement_LM.pdf .
```

## How to get a license file

An RTI license file is always required to run Persistence Service in a Docker container.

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
