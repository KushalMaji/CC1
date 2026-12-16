sudo apt update
sudo apt install openssh-client -y

cd ~/Downloads

chmod 400 MyKey.pem

ssh -i "MyKey.pem" ubuntu@YOUR_PUBLIC_IP

whoami
hostname
pwd
ls





SELECT *
FROM "StudentData1"
WHERE Department = 'CSE'