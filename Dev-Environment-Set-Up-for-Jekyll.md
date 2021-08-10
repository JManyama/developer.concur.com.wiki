### Summary
Steps for installing Jekyll on various operating systems are located here: https://jekyllrb.com/docs/installation/.

For installation specifically on Windows, here’s the direct link: https://jekyllrb.com/docs/installation/windows/

The steps below will specifically detail how to set up Jekyll on your local machine using Windows.

### Steps for Windows installation
1. Download Ruby 2.7 from this site: https://rubyinstaller.org/downloads/ 

![Download Ruby 2.7](https://github.com/JManyama/developer.concur.com/blob/preview/wiki_images/dev_center_ruby_install.jpg)

2. Once the download is installed, right-click on it, and click **Open**to launch the installation wizard.

3. Click **Next** through the set-up wizard, followed by **Finish**to complete the setup.

4. The Windows Command Prompt window will open, with the Ruby Installer package as displayed below:

![Ruby Installer Screen](https://github.com/JManyama/developer.concur.com/blob/preview/wiki_images/dev_center_ruby_install_result.png)

5. The **ridk install** command will ask which components you want to install.  Hit **Enter** to accept the default installation.
*This will be followed by a stream of outputs, and ultimately the message “**install MYSYS2 and MinGW succeeded**”* 

6. The initial prompt, *“**Which components shall be installed?**”* will repeat itself again. Just hit **Enter**  and this will close the command prompt window.

7. Next, open a fresh *Command Prompt* window

8. Run the command **ruby -v**. This will confirm the new version of Ruby installed:

![Confirm Ruby Version](https://github.com/JManyama/developer.concur.com/blob/preview/wiki_images/dev_center_ruby_v_command.jpg)

9. Next, run the command **gem install Jekyll bundler**. This will install both *Jekyll* and *Bundler* for you as shown below:

![Jekyll Bundler](https://github.com/JManyama/developer.concur.com/blob/preview/wiki_images/dev_center_gem_install_jekyll_bundler.jpg)






