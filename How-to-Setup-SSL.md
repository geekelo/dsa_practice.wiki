

**Copy the .cert file to the appropriate directory:**
Assuming your certificate file is located in src/certificates, copy it to the /usr/local/share/ca-certificates directory.


`sudo cp src/certificates/your_certificate.cert /usr/local/share/ca-certificates/`

**Update the trusted certificates:**
Update the CA certificates to include your new certificate.

`sudo update-ca-certificates`

### If it looks like the certificate wasn't added. This can happen for a few reasons. Here are some steps to troubleshoot and ensure the 
### certificate gets added:
1. **Check the Certificate Extension**: Make sure the certificate file has the `.crt` extension. If it has a different extension, rename it to `.crt`.

    ```bash
    sudo mv /usr/local/share/ca-certificates/p2p-api.yyy.local.cert /usr/local/share/ca-certificates/p2p-api.yyy.local.crt
    ```

2. **Re-run the Update Command**: After renaming, re-run the `update-ca-certificates` command.

    ```bash
    sudo update-ca-certificates
    ```

3. **Check the File Permissions**: Ensure the certificate file has the correct permissions.

    ```bash
    sudo chmod 644 /usr/local/share/ca-certificates/p2p-api.yyy.local.crt
    ```

4. **Verify the Certificate**: Ensure the certificate is valid and properly formatted. You can use `openssl` to check the certificate:

    ```bash
    openssl x509 -in /usr/local/share/ca-certificates/p2p-api.yyy.local.crt -noout -text
    ```

If the above steps don't resolve the issue, you might want to check the certificate content or the logs for more details. Let me know if you need further assistance!