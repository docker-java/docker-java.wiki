## Example code snippets:

###### Intialize docker client

```java
DockerClient dockerClient = new DockerClient("http://localhost:2375");
```

###### Get Docker info:

```java
Info info = dockerClient.infoCmd().exec();
System.out.print(info);
```

###### Search Docker repository:

```java
List<SearchItem> dockerSearch = dockerClient.searchImagesCmd("busybox").exec();
System.out.println("Search returned" + dockerSearch.toString());
```
###### Create new Docker container, wait for its start and stop it:

```java
ContainerCreateResponse container =
     dockerClient.createContainerCmd("busybox")
          .withCmd("touch", "/test")
                .exec();
dockerClient.startContainerCmd(container.id).exec();
dockerClient.waitContainerCmd(container.id).exec();
dockerClient.stopContainerCmd(container.id).exec();
```

###### Build container from Dockerfile
```java
File baseDir = new File("~/kpelykh/docker/netcat");

ClientResponse response = dockerClient.buildImageCmd(baseDir).exec();

StringWriter logwriter = new StringWriter();

try {
    LineIterator itr = IOUtils.lineIterator(response.getEntityInputStream(), "UTF-8");
    while (itr.hasNext()) {
        String line = itr.next();
        logwriter.write(line);
        LOG.info(line);
    }
} finally {
    IOUtils.closeQuietly(response.getEntityInputStream());
}
```