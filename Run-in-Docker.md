Our docker images ship with Microsoft Graph PowerShell preinstalled. This article shows how to get started using Microsoft Graph PowerShell in a Docker container.

## Using Microsoft Graph PowerShell in a container
1. Download the latest Microsoft Graph PowerShell image.
    ``` console
    docker pull mcr.microsoft.com/microsoftgraph/powershell
    ```
2. Run the Microsoft Graph PowerShell container in interactive mode.
    ``` console
    docker run -it mcr.microsoft.com/microsoftgraph/powershell pwsh
    ```
#### Remove image when no longer needed
``` console
docker rmi mcr.microsoft.com/microsoftgraph/powershell
```

## Next Steps
See [Get Started with Microsoft Graph PowerShell](https://docs.microsoft.com/powershell/microsoftgraph/get-started).
