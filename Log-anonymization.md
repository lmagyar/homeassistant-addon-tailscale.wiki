**These commands "anonymize" logs: after position 40 all numeric characters are replaced with '~'**

These are the slugs for the apps, replace it at the beginning of the commands below accordingly:
- Official TS app: **a0d7b954_tailscale**
- My forked app:   **09716aab_tailscale**
- Beta of my fork: **5a1729ad_tailscale-beta**

This command removes colors:

```
ha apps log 09716aab_tailscale --lines=2000 | awk -v pos=40 -F $'\n' '{gsub(/\033\[\d+m/,"")} length()>pos+1 {tail=substr($0,pos+1,length()-pos);gsub(/\d/,"~",tail);$0=substr($0,1,pos) tail} {print}'
```

This command preserves colors:

```
ha apps log 09716aab_tailscale --lines=2000 | awk -v pos=40 -F $'\n' 'BEGIN{for(n=0;n<=9;n++){up[sprintf("%c",n+48)]=sprintf("%c",n+65);dn[sprintf("%c",n+65)]=sprintf("%c",n+48)}} length()>pos+1 {while(match($0,/\033\[\d+m/)){len=split(substr($0,RSTART+2,RLENGTH-3),arr,"");new=substr($0,1,RSTART+1);for(i=1;i<=len;i++)new=new up[arr[i]];new=new substr($0,RSTART+RLENGTH-1);$0=new}; tail=substr($0,pos+1,length()-pos);gsub(/\d/,"~",tail);$0=substr($0,1,pos) tail; while(match($0,/\033\[[A-J]+m/)){len=split(substr($0,RSTART+2,RLENGTH-3),arr,"");new=substr($0,1,RSTART+1);for(i=1;i<=len;i++)new=new dn[arr[i]];new=new substr($0,RSTART+RLENGTH-1);$0=new}} {print}'
```
