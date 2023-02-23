The [CONTRIBUTING.md](https://github.com/pgRouting/pgrouting/blob/main/https://github.com/pgRouting/pgrouting/blob/main/CONTRIBUTING.md)
Was created on December 8, 2016 on [this commit](https://github.com/pgRouting/pgrouting/commit/34b933f144cf6cab04de7055c7bc404590c8f6f1)

The following command gives the following result
```
git log --pretty="format:user:%an date:%ad" --name-only --encoding=UTF-8 --before="2016-12-08" | \                      
grep user contributors.txt | \                                                                                          
awk -F"date" '{print $1}' names.txt | sort | uniq
```
| name | same as | Contributed After / PRs |
|---|---|---|
| = | | YES |
| $R0h!tH | Rohith Reddy | YES |
| Aaron W. Swenson | | YES |
| Alec Gosse | | https://github.com/pgRouting/pgrouting/pulls?q=is%3Apr+author%3Acgosse |
| Andrea Nardelli | Andrea Nardelli | [GSoC student](https://github.com/pgRouting/pgrouting/wiki/Google-Summer-of-Code) |
| anton | | |
| Bas Couwenberg | | YES |
| Clemens Werther | | https://github.com/pgRouting/pgrouting/pull/265 |
| cvvergara | Vicky Vergara | YES |
| daniel |Daniel Kastl | YES |
| Daniel Kastl |Daniel Kastl | YES |
| drnextgis | | https://github.com/pgRouting/pgrouting/pulls?q=is%3Apr+author%3Adrnextgis+|
| guest | | |
| Illedran | Andrea Nardelli | [GSoC student](https://github.com/pgRouting/pgrouting/wiki/Google-Summer-of-Code)|
| J Kishore kumar | J Kishore kumar| [GSoC student](https://github.com/pgRouting/pgrouting/wiki/Google-Summer-of-Code)|
| Jonathan Wakely | | |
| J Smith | | |
| kiorky | | |
| Kirill Müller | | |
| Kishore kumar J | J Kishore kumar| [GSoC student](https://github.com/pgRouting/pgrouting/wiki/Google-Summer-of-Code)|
| Ko Nagase | Ko Nagase | |
| m3th0s | | |
| manikanta-kondeti | |[GSoC student](https://github.com/pgRouting/pgrouting/wiki/Google-Summer-of-Code) |
| mapas de vicky | Vicky Vergara| YES |
| michael skinner | | |
| Mohammed Zia | | |
| nbrinckm | | |
| (no author) | | |
| Omar | | |
| petebp | | |
| Regina Obe | Regina Obe | YES |
| robe2 |Regina Obe | YES |
| rohith | Rohith Reddy| YES |
| Rohith Reddy |Rohith Reddy | YES |
| root | | YES |
| sanak |Ko Nagase | |
| Sandro Santilli | | |
| Stephen Mather | | |
| Stephen Woodbridge | | YES |
| takubo | | |
| The Gitter Badger | | |
| Vadim Zhukov | | |
| Varod | | |
| vicky |Vicky Vergara | YES |
| vicky vergara |Vicky Vergara | YES |
| Vicky Vergara |Vicky Vergara | YES |
| Vincent Picavet | | |
| yobiSource | | |
| zibon | | |


To get the contributors that also contributed after the Contribution agreement was created:

```
git log --pretty="format:user:%an" --name-only --encoding=UTF-8 --before="2016-12-08" | \                               
grep user | \                                                                                                           
awk -F"user:" '{print $2}' | sort | uniq > before.txt                                                                   
                                                                                                                        
git log --pretty="format:user:%an" --name-only --encoding=UTF-8 --after="2016-12-08" | \                                
grep user | \                                                                                                           
awk -F"user:" '{print $2}' | sort | uniq > after.txt                                                                    
                                                                                                                        
comm -12 before.txt after.txt                                                                                           
```

Giving the following result:
```
=
Aaron W. Swenson
Bas Couwenberg
cvvergara
Daniel Kastl
Regina Obe
robe2
Rohith Reddy
root
Stephen Woodbridge
Vicky Vergara
```

"Small" contributions made by the remaining contributors:

## guest
```
user:guest Wed May 23 02:29:36 2007 +0000
 README.routing | 1 +
 1 file changed, 1 insertion(+)

user:guest Wed May 23 02:19:39 2007 +0000
 README.routing | 1 -
 1 file changed, 1 deletion(-)

user:guest Wed May 23 01:56:07 2007 +0000
 README.routing | 1 +
 1 file changed, 1 insertion(+)
```

