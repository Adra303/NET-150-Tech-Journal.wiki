In this lab we had to create a network with different subnets to accommodate a different number of hosts for each company's department. In order to do this, we first must order the departments from the highest number of hosts to the department with the least number of hosts. To determine the CIDR look up a subnet chart on the internet. Sales needed 1200 hosts. The smallest CIDR that could accommodate that will be /21 which can host 2048 addresses. To determine the increment take the number of hosts from the chart (add two if using the first chart in google) and divide by 256. In this specific lab we were given 172.16.0.0 as the start. This will be the network address for sales. In order to determine the network address for manufacturing, add the increment to this number. This makes the network address for manufacturing 172.16.8.0. (If the increment is less than 1, keep the number in the location of the eight and change the number to the right). 
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-13a70b80-7fff-6477-cec3-b065e9cd0f53"><div dir="ltr" style="margin-left:-51.75pt;" align="left">

Name# | # Hosts | CIDR | Increment | Network Address | First Usable Host Address (One above the network address) | Last Usable Host Address (2 less than the next network address) | Broadcast Address (1 less than the next network address)
-- | -- | -- | -- | -- | -- | -- | --
Sales | 1200 | /21 | 8 | 172.16.0.0 | 172.16.0.1 | 172.16.7.254 | 172.16.7.255
Manufacturing | 612 | /22 | 4 | 172.16.8.0 | 172.16.8.1 | 172.16.11.254 | 172.16.11.255
Engineering | 31 | /26 | 0 | 172.16.12.0 | 172.16.12.1 | 172.16.12.62 | 172.16.12.63
Accounting | 24 | /27 | 0 | 172.16.12.64 (/26 hosts divided by 256 <1 so the 12 remained) | 172.16.12.65 | 172.16.12.94 | 172.16.12.95
HR | 10 | /28 | 0 | 172.16.12.96 | 172.16.12.97 (/27 is 32 hosts. I added this to the .64 to get .96) | 172.16.12.110 | 172.16.12.111
Routers | 2 | /30 | 0 | 172.16.12.112 | 172.16.12.113 | 172.16.12.114 | 172.16.12.115
  |   |   |   | 172.16.12.116 |   |   |  
  |   |   |   |   |   |   |  
  |   |   |   |   |   |   |  

</div><br /></b>