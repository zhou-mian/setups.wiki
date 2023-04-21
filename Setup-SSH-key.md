This guide is taken from the following [GitHub documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

## Generate new SSH key on device
Create a new SSH key from terminal, substitute the email with your GitHub email address:
```
ssh-keygen -t ed25519 -C "your_email@example.com"
```

When you're prompted to "Enter a file in which to save the key" (see below), you can press Enter to accept the default file location. Please note that if you created SSH keys previously, ssh-keygen may ask you to rewrite another key, in which case we recommend creating a custom-named SSH key. To do so, type the default file location and replace id_ssh_keyname with your custom key name.
```
> Enter a file in which to save the key (/home/YOU/.ssh/ALGORITHM):[Press enter]
```

At the prompt, type a secure passphrase. 
```
> Enter passphrase (empty for no passphrase): [Type a passphrase]
> Enter same passphrase again: [Type passphrase again]
```
## Add SSH key to the ssh-agent
We now add the newly generated SSH key to the ssh-aggent that will manage all your keys.
Start the ssh-agent in the background:
```
eval "$(ssh-agent -s)"
```

Then add your SSH private key to the ssh-agent.If you created your key with a different name, or if you are adding an existing key that has a different name, replace id_ed25519 in the command with the name of your private key file.
```
ssh-add ~/.ssh/id_ed25519
```

## Accessing the SSH public key
You can access the SSH public key by opening the SSH key file and copying its contents.
To directly copy the key:
```
cat ~/.ssh/id_ed25519.pub
```
Or alternatively, open the file in your favorite text editor (e.g. nano) and copy the contents to your clipboard:
```
nano ~/.ssh/id_ed25519.pub
```
