# Upgrade OS when it keeps downloading/rebooting

Hold shift + power button, reboot in safe mode, then upgrade OS.
- https://www.macworld.co.uk/how-to/fix-macos-installation-3624050/

# Upgrade XCode with another credential

Follow instructions on this page:
- https://stackoverflow.com/questions/11655116/how-to-update-xcode-with-a-new-apple-id#:~:text=Quit%20and%20restart%20AppStore%2C%20then,currently%20logged%2Din%20Apple%20user.&text=open%20a%20folder%20Finder%2D%3E%20Go,find%20Xcode%20in%20the%20folder.

I copied them as below:
> - Open Finder and navigate to Applications,
> - Ctrl+Click XCode and choose "Show Package Contents",
> - Expand the Contents directory and click _MASReceipt to select it,
> - Type Command+Delete to delete the directory permanently---you will be prompted for your credentials since this is a protected file.
> - Quit and restart AppStore, then find XCode. The button should now say "Free" or "Install" instead of "Update". Clicking it will update your XCode to the latest version as the currently logged-in Apple user.