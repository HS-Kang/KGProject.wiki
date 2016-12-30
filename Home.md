Welcome to the reeepo wiki!
Welcome to the reeepo wiki!
Welcome to the reeepo wiki!
Welcome to the reeepo wiki!
Welcome to the reeepo wiki!
Welcome to the reeepo wiki!
Welcome to the reeepo wiki!
Welcome to the reeepo wiki!
Welcome to the reeepo wiki!
Welcome to the reeepo wiki!
Welcome to the reeepo wiki!
Welcome to the reeepo wiki!sdkjl
kxclkzjx;clvjzx;lckjvz;lxkcjvlkzjxcv;lkjzxclkjvlzkcxjvlkzcjxvlkzjxcv;lkzjc;xlvkjz;lxckjv;lzkjvklzxjcv
zxlckvj;zlkcxjv;lzkcjxvlkzjcvlkzjxcvlkjz;lcxvjl;zxkcjv;lzkxcjv;lkxzcjvlkjxcvlkjxzcvlkjxclkvj

1. OS : CentOS6.X
    1) Group 생성
groupadd [option] [group_name]

*Group에 사용자 추가 
usermod [option] [group_name] [user_name]
*소속 그룹 조회
groups [user_name]
*group 비밀번호 변경/사용자 관리
gpasswd [group_name]
gpasswd [option] [user_name] [group_name]
-A [user_name] [group_name] : 사용자를 해당 그룹의 관리자로 임명
-a [user_name] [group_name] : 사용자를 해당 그룹의 사용자로 추가
-d [user_name] : 사용자를 해당 그룹에서 제거
*group 삭제
groupdel [group_name]

    2) User 생성
useradd [option] [user_name]
-d : 홈디렉토리를 지정
-g : 그룹을 지정해서 사용자를 생성한다. 해당그룹이 존재하는 상태에만 가능
-G : 기본그룹이외에 추가로 지정그룹에 속하게 한다.
-c : 사용자에 대한 설명을 추가한다.
-s : 사용자 쉘을 지정하여 생성
-D : /etc/default/useradd에 설정된 유저추가에 대한 기본설정을 보여준다.



install User : sepUser
Access Group : sepGroup

2. 디렉토리 관리
    1) Install directory
/engn001/original_source/<oss_name_version>
-> symbolic link
/engn001/<oss_name>
*wso2 cep 제외

    2) data directory
/fdsdata001/<oss_name>/data

   3) log directory
/fdslog001/<oss_name>/log

   4) 기타  
Configuration files....  : 별도 설정 안함..OSS 별로 확인 해 보자..
