* During the install, I'm getting pip errors that it cannot resolve and download packages!

    This is usually due to Docker not having dns servers set. Try setting DNS servers within `/etc/docker/daemon.json`
    ```
    {
      "dns": ["8.8.4.4", "8.8.8.8"]
    }
    ```