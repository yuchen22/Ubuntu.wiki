
X11 forwarding request failed on channel 0 
You are required to change your password immediately (root enforced) 
passwd: Authentication token manipulation error

Steps:
1. Restart
2. Esc(Once the progress bar appears)→grub
3. normal-Esc
4. Advanced options for Ubuntu (press 'Enter')
5. *Ubuntu, with Linux 5.4.0-81-generic (recovery mode)(press 'e')
6. 'recovery nomodeset dis_ucode_ldr'→'quiet splash rw init=/bin/bash' (press 'F10')
7. passwd username
8. Restart