1. Create a network, two subnets (Subnet1 and Subnet2), one router (Route1), one Security Group (SG1), and register two host nodes (H1 and H2)
1. Associate Subnet1 and Subnet2 to Route1
1. Add P1, P2 to Subnet1, both P1 and P2 bind to H2 
1. Add P3, P4 to Subnet2, P3 bind to H2, P4 bind to H1
1. Move P4 from H1 to H2
1. Add P5 to Subnet2 (w/o host_id), THEN update port to bind to H1