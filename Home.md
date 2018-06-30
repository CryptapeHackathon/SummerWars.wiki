
## 初始化游戏
#### 部署合约
使用txtool部署`register`合约

合约地址  `0xeb90eff94b3fa5a2641b7b8b360f1650c6eee123`

#### 初始化场景和剧情
调用register合约的init合约
```
python3 make_tx.py --privkey "cac25d7b75bfe5c825be7df78d715796ada1e20e3b0ae6dc9e5528f35643d600" --to "0xeb90eff94b3fa5a2641b7b8b360f1650c6eee123" --code "122f8d7f"
```
#### 系统合约
查询新手村(first)场景合约地址
```
rpc call --to "0xeb90eff94b3fa5a2641b7b8b360f1650c6eee123" --data "0xc63a695c"
0x000000000000000000000000bb4c4ad6d09db7ca0d26535a4d58db8a391a0dda
```
查询竞技场(fight)场景合约地址
```
rpc call --to "0xeb90eff94b3fa5a2641b7b8b360f1650c6eee123" --data "0x5cb10f74"
0x000000000000000000000000c740705c671a601f778945bc71de5d67881edd3d
```
查询世界信息(worldInfo)场景合约地址
```
rpc call --to "0xeb90eff94b3fa5a2641b7b8b360f1650c6eee123" --data "0x7ae57684"
0x00000000000000000000000007ab17a6facad56c5c2aeaaa99dd56423a8cf383
```
查询新手村中的玩家列表
```
rpc call --to "0x07ab17a6facad56c5c2aeaaa99dd56423a8cf383" --data "0x602b386e000000000000000000000000bb4c4ad6d09db7ca0d26535a4d58db8a391a0dda"
```
查询竞技场中的玩家列表
```
rpc call --to "0x07ab17a6facad56c5c2aeaaa99dd56423a8cf383" --data "0x602b386e000000000000000000000000c740705c671a601f778945bc71de5d67881edd3d"
```

## 游戏操作
#### NPC1
帐号信息
```
{
  "address": "0xa7d2ece9aade2cfe0d9a299807b9bd0434d9d756",
  "private": "0xcac25d7b75bfe5c825be7df78d715796ada1e20e3b0ae6dc9e5528f35643d600",
}
```
注册用户
```
rpc sendRawTransaction --address "0xeb90eff94b3fa5a2641b7b8b360f1650c6eee123" --chain-id 1 --private-key "0xcac25d7b75bfe5c825be7df78d715796ada1e20e3b0ae6dc9e5528f35643d600" --code "0xb60c8d58000000000000000000000000a7d2ece9aade2cfe0d9a299807b9bd0434d9d756" --quota 100000000
```
查询用户合约地址
```
rpc call --to "0xeb90eff94b3fa5a2641b7b8b360f1650c6eee123" --data "0x07991811000000000000000000000000a7d2ece9aade2cfe0d9a299807b9bd0434d9d756"
0x00000000000000000000000011a25753edc5db45c6f1f6cdb917aa16610fec16
```
查询该用户所在的场景
```
rpc call --to "0x11a25753edc5db45c6f1f6cdb917aa16610fec16" --data "0x4c447aea"
```
移动用户到竞技场
```
rpc sendRawTransaction --address "0x11a25753edc5db45c6f1f6cdb917aa16610fec16" --chain-id 1 --private-key "0xcac25d7b75bfe5c825be7df78d715796ada1e20e3b0ae6dc9e5528f35643d600" --code "0x3e9dd390000000000000000000000000c740705c671a601f778945bc71de5d67881edd3d000000000000a7d2ece9aade2cfe0d9a299807b9bd0434d9d756" --quota 100000000
```

#### NPC1
帐号信息
```
{
  "address": "0xc307d2253060aa0653fba4a90ab33f45e5e3f1d7",
  "private": "0x71e0d6801f2d6b8976f234d12e0dd398e91447e6ef2f50e33e7bdc64d402f8f3",
}
```
注册用户
```
rpc sendRawTransaction --address "0xeb90eff94b3fa5a2641b7b8b360f1650c6eee123" --chain-id 1 --private-key "0x71e0d6801f2d6b8976f234d12e0dd398e91447e6ef2f50e33e7bdc64d402f8f3" --code "0xb60c8d58000000000000000000000000c307d2253060aa0653fba4a90ab33f45e5e3f1d7" --quota 100000000
```
查询用户合约地址
```
rpc call --to "0xeb90eff94b3fa5a2641b7b8b360f1650c6eee123" --data "0x07991811000000000000000000000000c307d2253060aa0653fba4a90ab33f45e5e3f1d7"
0x000000000000000000000000e61198aa4dafeda89413bb07cc699d964fb5bf0f
```
查询该用户所在的场景
```
rpc call --to "0xe61198aa4dafeda89413bb07cc699d964fb5bf0f" --data "0x4c447aea"
```
移动用户到竞技场
```
rpc sendRawTransaction --address "0xe61198aa4dafeda89413bb07cc699d964fb5bf0f" --chain-id 1 --private-key "0x71e0d6801f2d6b8976f234d12e0dd398e91447e6ef2f50e33e7bdc64d402f8f3" --code "0x3e9dd390000000000000000000000000c740705c671a601f778945bc71de5d67881edd3d000000000000c307d2253060aa0653fba4a90ab33f45e5e3f1d7" --quota 100000000
```

## 合约所有接口信息
```
user@459d7d8aa829:~/cita/hackathon/SummerWars/contract/src$ solc --hash register.sol

======= address_array.sol:AddressArray =======
Function signatures: 

======= data/fight_story.sol:FightStory =======
Function signatures: 
4fe57782: FirstStory()
7582779a: getDatas(address)
0aae7a6b: info(address)
0f123d8d: process(address,address,uint256)

======= data/first_story.sol:FirstStory =======
Function signatures: 
0aae7a6b: info(address)
0f123d8d: process(address,address,uint256)

======= data/identity.sol:Identity =======
Function signatures: 
370158ea: info()
58e7ec3c: job()
3c8f1bbe: process(address,uint256,address)
ec556889: proxy()
266cf109: record()
4c447aea: scene()
a144f5fb: setJob(uint8,address)
97107d6d: setProxy(address)
3e9dd390: setScene(address,address)
b3b30836: setWeapon(uint256,address)
1b2e4442: updateRecord(uint256,address)
3a2b1d21: weapon()

======= data/scene.sol:Scene =======
Function signatures: 
7284e416: description()
370158ea: info()
04baa00b: kind()
516f279e: location()
06fdde03: name()
8da5cb5b: owner()
3c8f1bbe: process(address,uint256,address)
ec556889: proxy()
d992badb: setDescription(string,address)
55329b92: setKind(uint8,address)
a08d2231: setLocation(uint8,uint8,address)
ec07c2d1: setName(string,address)
a9d4630c: setProxy(address,address)

======= data/story.sol:Story =======
Function signatures: 
0aae7a6b: info(address)
0f123d8d: process(address,address,uint256)

======= data/world_info.sol:WorldInfo =======
Function signatures: 
4262021e: addScene(address)
40eb174f: deleteScene(address)
602b386e: getUsers(address)
32c57cec: scenes(uint256)
a318efcb: userEnter(address,address)
90285d59: userLeave(address,address)

======= register.sol:Register =======
Function signatures: 
5cb10f74: fightAddr()
7f2b5559: fightStoryAddr()
c63a695c: firstAddr()
9d9f55fa: firstStoryAddr()
07991811: idAddr(address)
122f8d7f: init_scenes()
b60c8d58: newId(address)
9c9e467b: newScene(address,string,address)
662d5ef9: sceneOpAddr()
38125216: userOpAddr()
7ae57684: worldInfoAddr()

======= scene_op.sol:SceneOp =======
Function signatures: 
3c8f1bbe: process(address,uint256,address)
d992badb: setDescription(string,address)
55329b92: setKind(uint8,address)
a08d2231: setLocation(uint8,uint8,address)
ec07c2d1: setName(string,address)
a9d4630c: setProxy(address,address)

======= type/register.sol:Reg =======
Function signatures: 
5cb10f74: fightAddr()
7f2b5559: fightStoryAddr()
c63a695c: firstAddr()
9d9f55fa: firstStoryAddr()
07991811: idAddr(address)
662d5ef9: sceneOpAddr()
38125216: userOpAddr()
7ae57684: worldInfoAddr()

======= user_op.sol:UserOp =======
Function signatures: 
3c8f1bbe: process(address,uint256,address)
a144f5fb: setJob(uint8,address)
3e9dd390: setScene(address,address)
b3b30836: setWeapon(uint256,address)
1b2e4442: updateRecord(uint256,address)
```