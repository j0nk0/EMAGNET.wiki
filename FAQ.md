# Frequently Asked Question


**Q: Why not just use curl to fetch the urls and use tor for change ip when we get temporary banned?**

> A: Cause then we must complete a captcha and we get href="https://www.cloudflare.com/5xx-error-landing?utm_source=iuam as response. If you just want to grab some uploads now and then from pastebin you can copy and paste below code in your shell.

> 
    cat << EOF > emagnet-curl.sh
    #!/bin/bash
    curl -Ls https://pastebin.com|grep -o -E 'href="([^"#]+)"' | cut -d'"' -f2|grep archive -A10 | sed -n 2,9p|sed 's/^/http:\/\/pastebin.com\/raw/g' > /tmp/.emagnet
    while read line; do wget -q \$line; done < /tmp/.emagnet
    clear
    printf "Successfully downloaded $(cat /tmp/.emagnet|wc -l) files from pastebin:\n$(cat /tmp/.emagnet|cut -d/ -f5|xargs)"
    EOF
    chmod +x emagnet-curl.sh
    bash emagnet-curl.sh 

## Output
![Screenshot](https://nr1.nu/faq-curl.gif)

## With Tor!
![Screenshot](https://nr1.nu/tor-failing.gif)

**Q: Why did you remove the feature for auto bruteforce leaked mail addresses?**

> A: Cause it was only added as alpha, i will re-add it to emagnet as soon as possible when things has become stable.

**Q: How can I search for visa or mastercards, i wanna know if my card has been leaked?**

> A: After you have fetched some uploads, copy and paste below in your shell:

`source /etc/emagnet.conf;grep -rieo '\(^\|[^0-9]\)\{1\}\([345]\{1\}[0-9]\{3\}\|6011\)\{1\}[-]\?[0-9]\{4\}[-]\?
[0-9]\{2\}[-]\?[0-9]\{2\}-\?[0-9]\{1,4\}\($\|[^0-9]\)\{1\}' $EMAGNET`

**Q: Emagnet giving me null as result and just trying again over and over again and pastebin asking for re-captcha. What should I do?**

> A: Open your browser, go to https://pastebin.com and enter the re-captch and then you will be able to continue, if this wont help - Wait for a while or use a VPN to get a new IP. No tool will work in this case unless you know how to bypass the captcha.
         