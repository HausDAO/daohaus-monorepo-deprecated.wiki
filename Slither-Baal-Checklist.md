- [shadowing-state](#shadowing-state) (2 results) (High)
- [incorrect-equality](#incorrect-equality) (4 results) (Medium)
- [locked-ether](#locked-ether) (4 results) (Medium)
- [reentrancy-no-eth](#reentrancy-no-eth) (1 results) (Medium)
- [uninitialized-local](#uninitialized-local) (6 results) (Medium)
- [unused-return](#unused-return) (1 results) (Medium)
- [missing-zero-check](#missing-zero-check) (3 results) (Low)
- [calls-loop](#calls-loop) (3 results) (Low)
- [variable-scope](#variable-scope) (1 results) (Low)
- [reentrancy-benign](#reentrancy-benign) (3 results) (Low)
- [reentrancy-events](#reentrancy-events) (6 results) (Low)
- [timestamp](#timestamp) (10 results) (Low)
- [assembly](#assembly) (6 results) (Informational)
- [pragma](#pragma) (2 results) (Informational)
- [costly-loop](#costly-loop) (3 results) (Informational)
- [dead-code](#dead-code) (1 results) (Informational)
- [solc-version](#solc-version) (20 results) (Informational)
- [low-level-calls](#low-level-calls) (7 results) (Informational)
- [missing-inheritance](#missing-inheritance) (1 results) (Informational)
- [naming-convention](#naming-convention) (14 results) (Informational)
- [too-many-digits](#too-many-digits) (3 results) (Informational)
- [constable-states](#constable-states) (2 results) (Optimization)
- [external-function](#external-function) (20 results) (Optimization)

## shadowing-state

Impact: High
Confidence: High

- [ ] ID-0
      [Loot.\_name](./contracts/LootERC20.sol#L19) shadows: - [ERC20.\_name](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L42)

./contracts/LootERC20.sol#L19

- [ ] ID-1
      [Loot.\_symbol](./contracts/LootERC20.sol#L20) shadows: - [ERC20.\_symbol](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L43)

./contracts/LootERC20.sol#L20

## incorrect-equality

Impact: Medium
Confidence: High

- [ ] ID-2
      [Baal.\_writeCheckpoint(address,uint256,uint256,uint256)](./contracts/Baal.sol#L785-L810) uses a dangerous strict equality: - [nCheckpoints != 0 && checkpoints[delegatee][nCheckpoints - 1].fromTimeStamp == timeStamp](./contracts/Baal.sol#L795-L797)

./contracts/Baal.sol#L785-L810

- [ ] ID-3
      [Baal.getPriorVotes(address,uint256)](./contracts/Baal.sol#L1256-L1284) uses a dangerous strict equality: - [cp.fromTimeStamp == timeStamp](./contracts/Baal.sol#L1278)

./contracts/Baal.sol#L1256-L1284

- [ ] ID-4
      [Baal.state(uint32)](./contracts/Baal.sol#L1193-L1227) uses a dangerous strict equality: - [prop.id == 0](./contracts/Baal.sol#L1195)

./contracts/Baal.sol#L1193-L1227

- [ ] ID-5
      [Baal.state(uint32)](./contracts/Baal.sol#L1193-L1227) uses a dangerous strict equality: - [prop.votingStarts == 0](./contracts/Baal.sol#L1203)

./contracts/Baal.sol#L1193-L1227

## locked-ether

Impact: Medium
Confidence: High

- [ ] ID-6
      Contract locking ether found:
      Contract [Baal](./contracts/Baal.sol#L52-L1405) has payable functions: - [Baal.submitProposal(bytes,uint32,string)](./contracts/Baal.sol#L353-L410) - [Baal.receive()](./contracts/Baal.sol#L1331)
      But does not have a function to withdraw the ether

./contracts/Baal.sol#L52-L1405

- [ ] ID-7
      Contract locking ether found:
      Contract [ShamanMinter](./contracts/tools/ShamanMinter.sol#L4-L18) has payable functions: - [ShamanMinter.doubler(address[])](./contracts/tools/ShamanMinter.sol#L11-L17)
      But does not have a function to withdraw the ether

./contracts/tools/ShamanMinter.sol#L4-L18

- [ ] ID-8
      Contract locking ether found:
      Contract [MultiSend](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L9-L66) has payable functions: - [MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65)
      But does not have a function to withdraw the ether

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L9-L66

- [ ] ID-9
      Contract locking ether found:
      Contract [RageQuitBank](./contracts/tools/RageQuitBank.sol#L4-L18) has payable functions: - [RageQuitBank.memberAction(address,uint96,uint96)](./contracts/tools/RageQuitBank.sol#L13-L17)
      But does not have a function to withdraw the ether

./contracts/tools/RageQuitBank.sol#L4-L18

## reentrancy-no-eth

Impact: Medium
Confidence: Medium

- [ ] ID-10
      Reentrancy in [Baal.\_ragequit(address,uint256,uint256,address[])](./contracts/Baal.sol#L651-L686):
      External calls: - [\_burnLoot(msg.sender,lootToBurn)](./contracts/Baal.sol#L662) - [lootToken.burn(from,loot)](./contracts/Baal.sol#L986)
      State variables written after the call(s): - [\_burnShares(msg.sender,sharesToBurn)](./contracts/Baal.sol#L667) - [totalSupply -= shares](./contracts/Baal.sol#L940)

./contracts/Baal.sol#L651-L686

## uninitialized-local

Impact: Medium
Confidence: Medium

- [ ] ID-11
      [ShamanMinter.doubler(address[]).amounts](./contracts/tools/ShamanMinter.sol#L12) is a local variable never initialized

./contracts/tools/ShamanMinter.sol#L12

- [ ] ID-12
      [Baal.setShamans(address[],uint256[]).i](./contracts/Baal.sol#L823) is a local variable never initialized

./contracts/Baal.sol#L823

- [ ] ID-13
      [Baal.advancedRagequit(address,uint256,uint256,address[]).i](./contracts/Baal.sol#L637) is a local variable never initialized

./contracts/Baal.sol#L637

- [ ] ID-14
      [Baal.setGuildTokens(address[]).i](./contracts/Baal.sol#L1004) is a local variable never initialized

./contracts/Baal.sol#L1004

- [ ] ID-15
      [Baal.unsetGuildTokens(uint256[]).i](./contracts/Baal.sol#L1022) is a local variable never initialized

./contracts/Baal.sol#L1022

- [ ] ID-16
      [Baal.\_ragequit(address,uint256,uint256,address[]).i](./contracts/Baal.sol#L670) is a local variable never initialized

./contracts/Baal.sol#L670

## unused-return

Impact: Medium
Confidence: Medium

- [ ] ID-17
      [TributeEscrow.submitTributeProposal(Baal,address,uint256,uint256,uint256,address,uint32,string)](./contracts/tools/TributeEscrow.sol#L89-L115) ignores return value by [baal.submitProposal(encodedProposal,expiration,details)](./contracts/tools/TributeEscrow.sol#L114)

./contracts/tools/TributeEscrow.sol#L89-L115

## missing-zero-check

Impact: Low
Confidence: Medium

- [ ] ID-18
      [Baal.setUp(bytes).\_multisendLibrary](./contracts/Baal.sol#L292) lacks a zero-check on : - [multisendLibrary = \_multisendLibrary](./contracts/Baal.sol#L307)

./contracts/Baal.sol#L292

- [ ] ID-19
      [BaalFactory.constructor(address).\_template](./contracts/Baal.sol#L1412) lacks a zero-check on : - [template = \_template](./contracts/Baal.sol#L1413)

./contracts/Baal.sol#L1412

- [ ] ID-20
      [RageQuitBank.init(address).\_baal](./contracts/tools/RageQuitBank.sol#L9) lacks a zero-check on : - [baal = \_baal](./contracts/tools/RageQuitBank.sol#L10)

./contracts/tools/RageQuitBank.sol#L9

## calls-loop

Impact: Low
Confidence: Medium

- [ ] ID-21
      [Baal.\_mintLoot(address,uint256)](./contracts/Baal.sol#L964-L967) has external calls inside a loop: [lootToken.mint(to,loot)](./contracts/Baal.sol#L965)

./contracts/Baal.sol#L964-L967

- [ ] ID-22
      [Baal.\_burnLoot(address,uint256)](./contracts/Baal.sol#L985-L988) has external calls inside a loop: [lootToken.burn(from,loot)](./contracts/Baal.sol#L986)

./contracts/Baal.sol#L985-L988

- [ ] ID-23
      [ShamanMinter.doubler(address[])](./contracts/tools/ShamanMinter.sol#L11-L17) has external calls inside a loop: [amounts[i] = (uint256(baal.balanceOf(members[i])))](./contracts/tools/ShamanMinter.sol#L14)

./contracts/tools/ShamanMinter.sol#L11-L17

## variable-scope

Impact: Low
Confidence: High

- [ ] ID-24
      Variable '[ECDSA.tryRecover(bytes32,bytes).r](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L62)' in [ECDSA.tryRecover(bytes32,bytes)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L86) potentially used before declaration: [r = mload(uint256)(signature + 0x20)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L79)

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L62

## reentrancy-benign

Impact: Low
Confidence: Medium

- [ ] ID-25
      Reentrancy in [Baal.\_ragequit(address,uint256,uint256,address[])](./contracts/Baal.sol#L651-L686):
      External calls: - [\_burnLoot(msg.sender,lootToBurn)](./contracts/Baal.sol#L662) - [lootToken.burn(from,loot)](./contracts/Baal.sol#L986)
      State variables written after the call(s): - [\_burnShares(msg.sender,sharesToBurn)](./contracts/Baal.sol#L667) - [balanceOf[from] -= shares](./contracts/Baal.sol#L938) - [\_burnShares(msg.sender,sharesToBurn)](./contracts/Baal.sol#L667) - [checkpoints[delegatee][nCheckpoints - 1].votes = newVotes](./contracts/Baal.sol#L799) - [checkpoints[delegatee][nCheckpoints] = Checkpoint(timeStamp,newVotes)](./contracts/Baal.sol#L801-L804) - [\_burnShares(msg.sender,sharesToBurn)](./contracts/Baal.sol#L667) - [numCheckpoints[delegatee] = nCheckpoints + 1](./contracts/Baal.sol#L805)

./contracts/Baal.sol#L651-L686

- [ ] ID-26
      Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L287-L344):
      External calls: - [lootToken.setUp(string(abi.encodePacked(\_name, LOOT)),string(abi.encodePacked(\_symbol,-LOOT)))](./contracts/Baal.sol#L302-L305)
      State variables written after the call(s): - [multisendLibrary = \_multisendLibrary](./contracts/Baal.sol#L307) - [status = 1](./contracts/Baal.sol#L343)

./contracts/Baal.sol#L287-L344

- [ ] ID-27
      Reentrancy in [Loot.transferFrom(address,address,uint256)](./contracts/LootERC20.sol#L71-L84):
      External calls: - [\_transfer(from,to,amount)](./contracts/LootERC20.sol#L76) - [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.lootPaused(),!transferable)](./contracts/LootERC20.sol#L158-L163)
      State variables written after the call(s): - [\_approve(from,msg.sender,currentAllowance - amount)](./contracts/LootERC20.sol#L80) - [\_allowances[owner][spender] = amount](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L318)

./contracts/LootERC20.sol#L71-L84

## reentrancy-events

Impact: Low
Confidence: Medium

- [ ] ID-28
      Reentrancy in [Baal.\_burnLoot(address,uint256)](./contracts/Baal.sol#L985-L988):
      External calls: - [lootToken.burn(from,loot)](./contracts/Baal.sol#L986)
      Event emitted after the call(s): - [TransferLoot(from,address(0),loot)](./contracts/Baal.sol#L987)

./contracts/Baal.sol#L985-L988

- [ ] ID-29
      Reentrancy in [Baal.\_mintLoot(address,uint256)](./contracts/Baal.sol#L964-L967):
      External calls: - [lootToken.mint(to,loot)](./contracts/Baal.sol#L965)
      Event emitted after the call(s): - [TransferLoot(address(0),to,loot)](./contracts/Baal.sol#L966)

./contracts/Baal.sol#L964-L967

- [ ] ID-30
      Reentrancy in [Baal.\_ragequit(address,uint256,uint256,address[])](./contracts/Baal.sol#L651-L686):
      External calls: - [\_burnLoot(msg.sender,lootToBurn)](./contracts/Baal.sol#L662) - [lootToken.burn(from,loot)](./contracts/Baal.sol#L986)
      Event emitted after the call(s): - [DelegateVotesChanged(delegatee,oldVotes,newVotes)](./contracts/Baal.sol#L809) - [\_burnShares(msg.sender,sharesToBurn)](./contracts/Baal.sol#L667) - [Ragequit(msg.sender,to,lootToBurn,sharesToBurn,tokens)](./contracts/Baal.sol#L685) - [Transfer(from,address(0),shares)](./contracts/Baal.sol#L945) - [\_burnShares(msg.sender,sharesToBurn)](./contracts/Baal.sol#L667)

./contracts/Baal.sol#L651-L686

- [ ] ID-31
      Reentrancy in [Baal.setUp(bytes)](./contracts/Baal.sol#L287-L344):
      External calls: - [lootToken.setUp(string(abi.encodePacked(\_name, LOOT)),string(abi.encodePacked(\_symbol,-LOOT)))](./contracts/Baal.sol#L302-L305)
      Event emitted after the call(s): - [SetupComplete(lootPaused,sharesPaused,gracePeriod,votingPeriod,proposalOffering,quorumPercent,sponsorThreshold,minRetentionPercent,name,symbol,guildTokens,totalSupply,totalLoot())](./contracts/Baal.sol#L327-L341)

./contracts/Baal.sol#L287-L344

- [ ] ID-32
      Reentrancy in [BaalFactory.summonBaal(bytes)](./contracts/Baal.sol#L1416-L1429):
      External calls: - [baal.setUp(initializationParams)](./contracts/Baal.sol#L1422)
      Event emitted after the call(s): - [SummonBaal(address(baal),loot)](./contracts/Baal.sol#L1426)

./contracts/Baal.sol#L1416-L1429

- [ ] ID-33
      Reentrancy in [Loot.transferFrom(address,address,uint256)](./contracts/LootERC20.sol#L71-L84):
      External calls: - [\_transfer(from,to,amount)](./contracts/LootERC20.sol#L76) - [require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.lootPaused(),!transferable)](./contracts/LootERC20.sol#L158-L163)
      Event emitted after the call(s): - [Approval(owner,spender,amount)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L319) - [\_approve(from,msg.sender,currentAllowance - amount)](./contracts/LootERC20.sol#L80)

./contracts/LootERC20.sol#L71-L84

## timestamp

Impact: Low
Confidence: Medium

- [ ] ID-34
      [Baal.submitProposal(bytes,uint32,string)](./contracts/Baal.sol#L353-L410) uses timestamp for comparisons
      Dangerous comparisons: - [require(bool,string)(expiration == 0 || expiration > block.timestamp + votingPeriod + gracePeriod,expired)](./contracts/Baal.sol#L358-L362)

./contracts/Baal.sol#L353-L410

- [ ] ID-35
      [Baal.sponsorProposal(uint32)](./contracts/Baal.sol#L414-L440) uses timestamp for comparisons
      Dangerous comparisons: - [require(bool,string)(prop.expiration == 0 || prop.expiration > block.timestamp + votingPeriod + gracePeriod,expired)](./contracts/Baal.sol#L419-L423)

./contracts/Baal.sol#L414-L440

- [ ] ID-36
      [Baal.processProposal(uint32,bytes)](./contracts/Baal.sol#L521-L575) uses timestamp for comparisons
      Dangerous comparisons: - [prop.expiration != 0 && prop.expiration < block.timestamp](./contracts/Baal.sol#L548)

./contracts/Baal.sol#L521-L575

- [ ] ID-37
      [Baal.cancelProposal(uint32)](./contracts/Baal.sol#L596-L608) uses timestamp for comparisons
      Dangerous comparisons: - [require(bool,string)(msg.sender == prop.sponsor || getPriorVotes(prop.sponsor,block.timestamp - 1) < sponsorThreshold || isGovernor(msg.sender),!cancellable)](./contracts/Baal.sol#L599-L605)

./contracts/Baal.sol#L596-L608

- [ ] ID-38
      [Baal.delegateBySig(address,uint256,uint256,bytes)](./contracts/Baal.sol#L699-L729) uses timestamp for comparisons
      Dangerous comparisons: - [require(bool,string)(deadline == 0 || deadline < block.timestamp,expired)](./contracts/Baal.sol#L726)

./contracts/Baal.sol#L699-L729

- [ ] ID-39
      [Baal.\_writeCheckpoint(address,uint256,uint256,uint256)](./contracts/Baal.sol#L785-L810) uses timestamp for comparisons
      Dangerous comparisons: - [nCheckpoints != 0 && checkpoints[delegatee][nCheckpoints - 1].fromTimeStamp == timeStamp](./contracts/Baal.sol#L795-L797)

./contracts/Baal.sol#L785-L810

- [ ] ID-40
      [Baal.permit(address,address,uint256,uint256,bytes)](./contracts/Baal.sol#L1087-L1126) uses timestamp for comparisons
      Dangerous comparisons: - [require(bool,string)(block.timestamp <= deadline,expired)](./contracts/Baal.sol#L1122)

./contracts/Baal.sol#L1087-L1126

- [ ] ID-41
      [Baal.state(uint32)](./contracts/Baal.sol#L1193-L1227) uses timestamp for comparisons
      Dangerous comparisons: - [prop.id == 0](./contracts/Baal.sol#L1195) - [prop.votingStarts == 0](./contracts/Baal.sol#L1203) - [block.timestamp <= prop.votingEnds](./contracts/Baal.sol#L1207) - [block.timestamp <= prop.graceEnds](./contracts/Baal.sol#L1211) - [prop.noVotes >= prop.yesVotes](./contracts/Baal.sol#L1215)

./contracts/Baal.sol#L1193-L1227

- [ ] ID-42
      [Baal.getPriorVotes(address,uint256)](./contracts/Baal.sol#L1256-L1284) uses timestamp for comparisons
      Dangerous comparisons: - [require(bool,string)(timeStamp < block.timestamp,!determined)](./contracts/Baal.sol#L1261) - [checkpoints[account][nCheckpoints - 1].fromTimeStamp <= timeStamp](./contracts/Baal.sol#L1268-L1269) - [checkpoints[account][0].fromTimeStamp > timeStamp](./contracts/Baal.sol#L1271) - [cp.fromTimeStamp == timeStamp](./contracts/Baal.sol#L1278) - [cp.fromTimeStamp < timeStamp](./contracts/Baal.sol#L1279)

./contracts/Baal.sol#L1256-L1284

- [ ] ID-43
      [Loot.permit(address,address,uint256,uint256,bytes)](./contracts/LootERC20.sol#L106-L145) uses timestamp for comparisons
      Dangerous comparisons: - [require(bool,string)(block.timestamp <= deadline,expired)](./contracts/LootERC20.sol#L141)

./contracts/LootERC20.sol#L106-L145

## assembly

Impact: Informational
Confidence: High

- [ ] ID-44
      [Executor.execute(address,uint256,bytes,Enum.Operation,uint256)](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L8-L26) uses assembly - [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L17-L19) - [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L22-L24)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L8-L26

- [ ] ID-45
      [Address.verifyCallResult(bool,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L201-L221) uses assembly - [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/Address.sol#L213-L216)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L201-L221

- [ ] ID-46
      [ECDSA.tryRecover(bytes32,bytes)](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L86) uses assembly - [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L67-L71) - [INLINE ASM](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L78-L81)

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L57-L86

- [ ] ID-47
      [CloneFactory.createClone(address)](./contracts/Baal.sol#L32-L47) uses assembly - [INLINE ASM](./contracts/Baal.sol#L34-L46)

./contracts/Baal.sol#L32-L47

- [ ] ID-48
      [console.\_sendLogPayload(bytes)](./node_modules/hardhat/console.sol#L7-L14) uses assembly - [INLINE ASM](./node_modules/hardhat/console.sol#L10-L13)

./node_modules/hardhat/console.sol#L7-L14

- [ ] ID-49
      [MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65) uses assembly - [INLINE ASM](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L29-L64)

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65

## pragma

Impact: Informational
Confidence: High

- [ ] ID-50
      Different versions of Solidity is used: - Version used: ['>=0.4.22<0.9.0', '>=0.7.0<0.9.0', '>=0.8.0', '^0.8.0', '^0.8.1'] - [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2) - [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#L2) - [^0.8.0](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4) - [^0.8.0](./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4) - [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4) - [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4) - [^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4) - [^0.8.1](./node_modules/@openzeppelin/contracts/utils/Address.sol#L4) - [^0.8.0](./node_modules/@openzeppelin/contracts/utils/Context.sol#L4) - [^0.8.0](./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4) - [^0.8.0](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4) - [>=0.8.0](./contracts/Baal.sol#L10) - [>=0.8.0](./contracts/LootERC20.sol#L1) - [>=0.8.0](./contracts/mock/MockBaal.sol#L2) - [>=0.8.0](./contracts/tools/ShamanMinter.sol#L2) - [>=0.8.0](./contracts/tools/TributeEscrow.sol#L2) - [>=0.4.22<0.9.0](./node_modules/hardhat/console.sol#L2)

./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2

- [ ] ID-51
      Different versions of Solidity is used: - Version used: ['>=0.7.0<0.9.0', '^0.8.7'] - [>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2) - [^0.8.7](./contracts/fixtures/GnosisImports.sol#L2)

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2

## costly-loop

Impact: Informational
Confidence: Medium

- [ ] ID-52
      [Baal.\_mintShares(address,uint256)](./contracts/Baal.sol#L901-L919) has costly operations inside a loop: - [totalSupply += shares](./contracts/Baal.sol#L912)

./contracts/Baal.sol#L901-L919

- [ ] ID-53
      [Baal.\_burnShares(address,uint256)](./contracts/Baal.sol#L937-L946) has costly operations inside a loop: - [totalSupply -= shares](./contracts/Baal.sol#L940)

./contracts/Baal.sol#L937-L946

- [ ] ID-54
      [Baal.unsetGuildTokens(uint256[])](./contracts/Baal.sol#L1018-L1029) has costly operations inside a loop: - [guildTokens.pop()](./contracts/Baal.sol#L1026)

./contracts/Baal.sol#L1018-L1029

## dead-code

Impact: Informational
Confidence: Medium

- [ ] ID-55
      [Baal.\_safeTransferFrom(address,address,address,uint256)](./contracts/Baal.sol#L1391-L1404) is never used and should be removed

./contracts/Baal.sol#L1391-L1404

## solc-version

Impact: Informational
Confidence: High

- [ ] ID-56
      Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#L2

- [ ] ID-57
      Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#L2

- [ ] ID-58
      Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L4

- [ ] ID-59
      Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#L4

- [ ] ID-60
      Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L4

- [ ] ID-61
      Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#L4

- [ ] ID-62
      Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#L4

- [ ] ID-63
      Pragma version[^0.8.1](./node_modules/@openzeppelin/contracts/utils/Address.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Address.sol#L4

- [ ] ID-64
      Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/Context.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Context.sol#L4

- [ ] ID-65
      Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/Strings.sol#L4

- [ ] ID-66
      Pragma version[^0.8.0](./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4) allows old versions

./node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#L4

- [ ] ID-67
      Pragma version[>=0.8.0](./contracts/Baal.sol#L10) allows old versions

./contracts/Baal.sol#L10

- [ ] ID-68
      Pragma version[>=0.8.0](./contracts/LootERC20.sol#L1) allows old versions

./contracts/LootERC20.sol#L1

- [ ] ID-69
      Pragma version[>=0.8.0](./contracts/mock/MockBaal.sol#L2) allows old versions

./contracts/mock/MockBaal.sol#L2

- [ ] ID-70
      Pragma version[>=0.8.0](./contracts/tools/ShamanMinter.sol#L2) allows old versions

./contracts/tools/ShamanMinter.sol#L2

- [ ] ID-71
      Pragma version[>=0.8.0](./contracts/tools/TributeEscrow.sol#L2) allows old versions

./contracts/tools/TributeEscrow.sol#L2

- [ ] ID-72
      Pragma version[>=0.4.22<0.9.0](./node_modules/hardhat/console.sol#L2) is too complex

./node_modules/hardhat/console.sol#L2

- [ ] ID-73
      Pragma version[>=0.7.0<0.9.0](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2) is too complex

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L2

- [ ] ID-74
      Pragma version[>=0.8.0](./contracts/mock/TestERC20.sol#L2) allows old versions

./contracts/mock/TestERC20.sol#L2

- [ ] ID-75
      Pragma version[>=0.8.0](./contracts/tools/RageQuitBank.sol#L2) allows old versions

./contracts/tools/RageQuitBank.sol#L2

## low-level-calls

Impact: Informational
Confidence: High

- [ ] ID-76
      Low level call in [Address.sendValue(address,uint256)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L60-L65): - [(success) = recipient.call{value: amount}()](./node_modules/@openzeppelin/contracts/utils/Address.sol#L63)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L60-L65

- [ ] ID-77
      Low level call in [Address.functionCallWithValue(address,bytes,uint256,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L128-L139): - [(success,returndata) = target.call{value: value}(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L137)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L128-L139

- [ ] ID-78
      Low level call in [Address.functionStaticCall(address,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L157-L166): - [(success,returndata) = target.staticcall(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L164)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L157-L166

- [ ] ID-79
      Low level call in [Address.functionDelegateCall(address,bytes,string)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L184-L193): - [(success,returndata) = target.delegatecall(data)](./node_modules/@openzeppelin/contracts/utils/Address.sol#L191)

./node_modules/@openzeppelin/contracts/utils/Address.sol#L184-L193

- [ ] ID-80
      Low level call in [Baal.\_ragequit(address,uint256,uint256,address[])](./contracts/Baal.sol#L651-L686): - [(balanceData) = tokens[i].staticcall(abi.encodeWithSelector(0x70a08231,address(this)))](./contracts/Baal.sol#L671-L673)

./contracts/Baal.sol#L651-L686

- [ ] ID-81
      Low level call in [Baal.\_safeTransfer(address,address,uint256)](./contracts/Baal.sol#L1376-L1388): - [(success,data) = token.call(abi.encodeWithSelector(0xa9059cbb,to,amount))](./contracts/Baal.sol#L1381-L1383)

./contracts/Baal.sol#L1376-L1388

- [ ] ID-82
      Low level call in [Baal.\_safeTransferFrom(address,address,address,uint256)](./contracts/Baal.sol#L1391-L1404): - [(success,data) = token.call(abi.encodeWithSelector(0x23b872dd,from,to,amount))](./contracts/Baal.sol#L1397-L1399)

./contracts/Baal.sol#L1391-L1404

## missing-inheritance

Impact: Informational
Confidence: High

- [ ] ID-83
      [Loot](./contracts/LootERC20.sol#L15-L165) should inherit from [ILoot](./contracts/Baal.sol#L18-L28)

./contracts/LootERC20.sol#L15-L165

## naming-convention

Impact: Informational
Confidence: High

- [ ] ID-84
      Parameter [Baal.setUp(bytes).\_initializationParams](./contracts/Baal.sol#L287) is not in mixedCase

./contracts/Baal.sol#L287

- [ ] ID-85
      Parameter [Baal.setShamans(address[],uint256[]).\_shamans](./contracts/Baal.sol#L819) is not in mixedCase

./contracts/Baal.sol#L819

- [ ] ID-86
      Parameter [Baal.setShamans(address[],uint256[]).\_permissions](./contracts/Baal.sol#L820) is not in mixedCase

./contracts/Baal.sol#L820

- [ ] ID-87
      Parameter [Baal.setGuildTokens(address[]).\_tokens](./contracts/Baal.sol#L1000) is not in mixedCase

./contracts/Baal.sol#L1000

- [ ] ID-88
      Parameter [Baal.unsetGuildTokens(uint256[]).\_tokenIndexes](./contracts/Baal.sol#L1018) is not in mixedCase

./contracts/Baal.sol#L1018

- [ ] ID-89
      Parameter [Baal.setGovernanceConfig(bytes).\_governanceConfig](./contracts/Baal.sol#L1033) is not in mixedCase

./contracts/Baal.sol#L1033

- [ ] ID-90
      Parameter [Baal.hashOperation(bytes).\_transactions](./contracts/Baal.sol#L1366) is not in mixedCase

./contracts/Baal.sol#L1366

- [ ] ID-91
      Parameter [MockBaal.mintLoot(address,uint256).\_to](./contracts/mock/MockBaal.sol#L26) is not in mixedCase

./contracts/mock/MockBaal.sol#L26

- [ ] ID-92
      Parameter [MockBaal.mintLoot(address,uint256).\_amount](./contracts/mock/MockBaal.sol#L26) is not in mixedCase

./contracts/mock/MockBaal.sol#L26

- [ ] ID-93
      Parameter [MockBaal.burnLoot(address,uint256).\_from](./contracts/mock/MockBaal.sol#L30) is not in mixedCase

./contracts/mock/MockBaal.sol#L30

- [ ] ID-94
      Parameter [MockBaal.burnLoot(address,uint256).\_amount](./contracts/mock/MockBaal.sol#L30) is not in mixedCase

./contracts/mock/MockBaal.sol#L30

- [ ] ID-95
      Parameter [ShamanMinter.init(address).\_baal](./contracts/tools/ShamanMinter.sol#L7) is not in mixedCase

./contracts/tools/ShamanMinter.sol#L7

- [ ] ID-96
      Contract [console](./node_modules/hardhat/console.sol#L4-L1532) is not in CapWords

./node_modules/hardhat/console.sol#L4-L1532

- [ ] ID-97
      Parameter [RageQuitBank.init(address).\_baal](./contracts/tools/RageQuitBank.sol#L9) is not in mixedCase

./contracts/tools/RageQuitBank.sol#L9

## too-many-digits

Impact: Informational
Confidence: Medium

- [ ] ID-98
      [CloneFactory.createClone(address)](./contracts/Baal.sol#L32-L47) uses literals with too many digits: - [mstore(uint256,uint256)(clone_createClone_asm_0,0x3d602d80600a3d3981f3363d3d373d3d3d363d73000000000000000000000000)](./contracts/Baal.sol#L36-L39)

./contracts/Baal.sol#L32-L47

- [ ] ID-99
      [CloneFactory.createClone(address)](./contracts/Baal.sol#L32-L47) uses literals with too many digits: - [mstore(uint256,uint256)(clone_createClone_asm_0 + 0x28,0x5af43d82803e903d91602b57fd5bf30000000000000000000000000000000000)](./contracts/Baal.sol#L41-L44)

./contracts/Baal.sol#L32-L47

- [ ] ID-100
      [console.slitherConstructorConstantVariables()](./node_modules/hardhat/console.sol#L4-L1532) uses literals with too many digits: - [CONSOLE_ADDRESS = address(0x000000000000000000636F6e736F6c652e6c6f67)](./node_modules/hardhat/console.sol#L5)

./node_modules/hardhat/console.sol#L4-L1532

## constable-states

Impact: Optimization
Confidence: High

- [ ] ID-101
      [RageQuitBank.lootRate](./contracts/tools/RageQuitBank.sol#L6) should be constant

./contracts/tools/RageQuitBank.sol#L6

- [ ] ID-102
      [RageQuitBank.shareRate](./contracts/tools/RageQuitBank.sol#L7) should be constant

./contracts/tools/RageQuitBank.sol#L7

## external-function

Impact: Optimization
Confidence: High

- [ ] ID-103
      renounceOwnership() should be declared external: - [Ownable.renounceOwnership()](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L54-L56)

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L54-L56

- [ ] ID-104
      transferOwnership(address) should be declared external: - [Ownable.transferOwnership(address)](./node_modules/@openzeppelin/contracts/access/Ownable.sol#L62-L65)

./node_modules/@openzeppelin/contracts/access/Ownable.sol#L62-L65

- [ ] ID-105
      name() should be declared external: - [ERC20.name()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L62-L64) - [Loot.name()](./contracts/LootERC20.sol#L57-L59)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L62-L64

- [ ] ID-106
      symbol() should be declared external: - [ERC20.symbol()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L70-L72) - [Loot.symbol()](./contracts/LootERC20.sol#L62-L64)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L70-L72

- [ ] ID-107
      decimals() should be declared external: - [ERC20.decimals()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L87-L89)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L87-L89

- [ ] ID-108
      totalSupply() should be declared external: - [ERC20.totalSupply()](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L94-L96)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L94-L96

- [ ] ID-109
      balanceOf(address) should be declared external: - [ERC20.balanceOf(address)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L101-L103)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L101-L103

- [ ] ID-110
      transfer(address,uint256) should be declared external: - [ERC20.transfer(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L113-L117)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L113-L117

- [ ] ID-111
      approve(address,uint256) should be declared external: - [ERC20.approve(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L136-L140)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L136-L140

- [ ] ID-112
      transferFrom(address,address,uint256) should be declared external: - [ERC20.transferFrom(address,address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L158-L167) - [Loot.transferFrom(address,address,uint256)](./contracts/LootERC20.sol#L71-L84)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L158-L167

- [ ] ID-113
      increaseAllowance(address,uint256) should be declared external: - [ERC20.increaseAllowance(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L181-L185)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L181-L185

- [ ] ID-114
      decreaseAllowance(address,uint256) should be declared external: - [ERC20.decreaseAllowance(address,uint256)](./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L201-L210)

./node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#L201-L210

- [ ] ID-115
      setUp(bytes) should be declared external: - [Baal.setUp(bytes)](./contracts/Baal.sol#L287-L344)

./contracts/Baal.sol#L287-L344

- [ ] ID-116
      getProposalStatus(uint32) should be declared external: - [Baal.getProposalStatus(uint32)](./contracts/Baal.sol#L1232-L1234)

./contracts/Baal.sol#L1232-L1234

- [ ] ID-117
      getGuildTokens() should be declared external: - [Baal.getGuildTokens()](./contracts/Baal.sol#L1288-L1290)

./contracts/Baal.sol#L1288-L1290

- [ ] ID-118
      setUp(string,string) should be declared external: - [Loot.setUp(string,string)](./contracts/LootERC20.sol#L47-L54)

./contracts/LootERC20.sol#L47-L54

- [ ] ID-119
      mint(address,uint256) should be declared external: - [Loot.mint(address,uint256)](./contracts/LootERC20.sol#L89-L91)

./contracts/LootERC20.sol#L89-L91

- [ ] ID-120
      burn(address,uint256) should be declared external: - [Loot.burn(address,uint256)](./contracts/LootERC20.sol#L96-L98)

./contracts/LootERC20.sol#L96-L98

- [ ] ID-121
      submitTributeProposal(Baal,address,uint256,uint256,uint256,address,uint32,string) should be declared external: - [TributeEscrow.submitTributeProposal(Baal,address,uint256,uint256,uint256,address,uint32,string)](./contracts/tools/TributeEscrow.sol#L89-L115)

./contracts/tools/TributeEscrow.sol#L89-L115

- [ ] ID-122
      multiSend(bytes) should be declared external: - [MultiSend.multiSend(bytes)](./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65)

./node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#L26-L65

./ analyzed (24 contracts with 77 detectors), 123 result(s) found
