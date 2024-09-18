### Adding DNS Records for nested1-3 to DC1

![{D1D31695-B156-4D08-ACEB-DD2776AAEBCD}](https://github.com/user-attachments/assets/770ceedf-f700-4af6-a481-1d7e218fc46c)

![{DE3858A2-6246-4F75-813D-FF0B05B67430}](https://github.com/user-attachments/assets/f6d88951-99ce-4441-a98a-2ecaecd1437c)

View the A records in PowerShell with ```Get-DnsServerResourceRecord -ZoneName yourname.local -RRType A```

![image](https://github.com/user-attachments/assets/ef110607-d032-468a-8646-17e632aedab3)

### ESXi Auto-Start

Under Virtual Machines (left sidebar) enable Autostart on each VM

Using the same menu, make sure they autostart in this order:
1. pf 
2. mgmt1 
3. ad
4. vCenter

![image](https://github.com/user-attachments/assets/395aff1c-a0a1-45d3-882a-b51c4439f8eb)

# ESXi Virtual Appliances