# MagicBoot-Server
MagicBoot is a Open Source computer deployment system.\
It start's a computer over the network (PXE boot) and decide on the assigned image what a software is stared.\
We support Windows and Clonezilla images.

For Windows images, we start a WindowsPE iso (with our client integrated) and apply the image with [DISM](https://msdn.microsoft.com/en-en/library/windows/hardware/dn938351(v=vs.85).aspx). Clonezilla images are restored with the original software and restore the assigned image.

Before you start with our software you need install 2 dependencies.

### Dependencies
- MongoDB (https://mongodb.org)
- NodeJS (https://nodejs.org)
