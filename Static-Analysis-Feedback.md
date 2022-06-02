## [State Variable Shadowing](https://github.com/crytic/slither/wiki/Detector-Documentation#state-variable-shadowing)

- Loot.\_name (contracts/LootERC20.sol#19) shadows: - ERC20.\_name (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#42)
- Loot.\_symbol (contracts/LootERC20.sol#20) shadows: - ERC20.\_symbol (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#43)

## [Dangerous Strict Equalities](https://github.com/crytic/slither/wiki/Detector-Documentation#dangerous-strict-equalities)

- Baal.\_writeCheckpoint(address,uint256,uint256,uint256) (contracts/Baal.sol#785-810) uses a dangerous strict equality: - nCheckpoints != 0 && checkpoints[delegatee][ncheckpoints - 1].fromTimeStamp == timeStamp (contracts/Baal.sol#795-797)
- Baal.getPriorVotes(address,uint256) (contracts/Baal.sol#1256-1284) uses a dangerous strict equality: - cp.fromTimeStamp == timeStamp (contracts/Baal.sol#1278)
- Baal.state(uint32) (contracts/Baal.sol#1193-1227) uses a dangerous strict equality: - prop.id == 0 (contracts/Baal.sol#1195)
- Baal.state(uint32) (contracts/Baal.sol#1193-1227) uses a dangerous strict equality: - prop.votingStarts == 0 (contracts/Baal.sol#1203)

## [Contracts that Lock Ether](https://github.com/crytic/slither/wiki/Detector-Documentation#contracts-that-lock-ether)

Contract locking ether found:

- Contract Baal (contracts/Baal.sol#52-1405) has payable functions: - Baal.submitProposal(bytes,uint32,string) (contracts/Baal.sol#353-410) - Baal.receive() (contracts/Baal.sol#1331)

But does not have a function to withdraw the ether

Contract locking ether found:

- Contract ShamanMinter (contracts/tools/ShamanMinter.sol#4-18) has payable functions: - ShamanMinter.doubler(address[]) (contracts/tools/ShamanMinter.sol#11-17)

But does not have a function to withdraw the ether

Contract locking ether found:

- Contract MultiSend (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#9-66) has payable functions: - MultiSend.multiSend(bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#26-65)

But does not have a function to withdraw the ether

Contract locking ether found:

Contract RageQuitBank (contracts/tools/RageQuitBank.sol#4-18) has payable functions: - RageQuitBank.memberAction(address,uint96,uint96) (contracts/tools/RageQuitBank.sol#13-17)

But does not have a function to withdraw the ether

## [Reentrancy Vulnerabilities](https://github.com/crytic/slither/wiki/Detector-Documentation#reentrancy-vulnerabilities-1)

- Reentrancy in Baal.\_ragequit(address,uint256,uint256,address[]) (contracts/Baal.sol#651-686):
- External calls: - \_burnLoot(msg.sender,lootToBurn) (contracts/Baal.sol#662) - lootToken.burn(from,loot) (contracts/Baal.sol#986)
- State variables written after the call(s): - \_burnShares(msg.sender,sharesToBurn) (contracts/Baal.sol#667) - totalSupply -= shares (contracts/Baal.sol#940)

## [Uninitialized Local Variables](https://github.com/crytic/slither/wiki/Detector-Documentation#uninitialized-local-variables)

- Baal.\_ragequit(address,uint256,uint256,address[]).i (contracts/Baal.sol#670) is a local variable never initialized
- Baal.advancedRagequit(address,uint256,uint256,address[]).i (contracts/Baal.sol#637) is a local variable never initialized
- Baal.setShamans(address[],uint256[]).i (contracts/Baal.sol#823) is a local variable never initialized
- Baal.unsetGuildTokens(uint256[]).i (contracts/Baal.sol#1022) is a local variable never initialized
- ShamanMinter.doubler(address[]).amounts (contracts/tools/ShamanMinter.sol#12) is a local variable never initialized
- Baal.setGuildTokens(address[]).i (contracts/Baal.sol#1004) is a local variable never initialized

## [Unused Return](https://github.com/crytic/slither/wiki/Detector-Documentation#unused-return)

- TributeEscrow.submitTributeProposal(Baal,address,uint256,uint256,uint256,address,uint32,string) (contracts/tools/TributeEscrow.sol#89-115) ignores return value by baal.submitProposal(encodedProposal,expiration,details) (contracts/tools/TributeEscrow.sol#114)

## [Missing Zero Address Validation](https://github.com/crytic/slither/wiki/Detector-Documentation#missing-zero-address-validation)

- Baal.setUp(bytes).\_multisendLibrary (contracts/Baal.sol#292) lacks a zero-check on : multisendLibrary = \_multisendLibrary (contracts/Baal.sol#307)
- BaalFactory.constructor(address).\_template (contracts/Baal.sol#1412) lacks a zero-check on : - template = \_template (contracts/Baal.sol#1413)

## [Missing Zero Address Validation](https://github.com/crytic/slither/wiki/Detector-Documentation#missing-zero-address-validation)

- RageQuitBank.init(address).\_baal (contracts/tools/RageQuitBank.sol#9) lacks a zero-check on : - baal = \_baal (contracts/tools/RageQuitBank.sol#10)

## [Calls Inside a Loop](https://github.com/crytic/slither/wiki/Detector-Documentation/#calls-inside-a-loop)

- Baal.\_mintLoot(address,uint256) (contracts/Baal.sol#964-967) has external calls inside a loop: lootToken.mint(to,loot) (contracts/Baal.sol#965)
- Baal.\_burnLoot(address,uint256) (contracts/Baal.sol#985-988) has external calls inside a loop: lootToken.burn(from,loot) (contracts/Baal.sol#986)
- ShamanMinter.doubler(address[]) (contracts/tools/ShamanMinter.sol#11-17) has external calls inside a loop: amounts[i] = (uint256(baal.balanceOf(members[i]))) (contracts/tools/ShamanMinter.sol#14)

## [Pre-declaration Usage of Local Variables](https://github.com/crytic/slither/wiki/Detector-Documentation#pre-declaration-usage-of-local-variables)

- Variable 'ECDSA.tryRecover(bytes32,bytes).r (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#62)' in ECDSA.tryRecover(bytes32,bytes) (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#57-86) potentially used before declaration: r = mload(uint256)(signature + 0x20) (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#79)

## [Reentrancy Vulnerabilities 2](https://github.com/crytic/slither/wiki/Detector-Documentation#reentrancy-vulnerabilities-2)

- Reentrancy in Baal.\_ragequit(address,uint256,uint256,address[]) (contracts/Baal.sol#651-686):
- External calls: - \_burnLoot(msg.sender,lootToBurn) (contracts/Baal.sol#662) - lootToken.burn(from,loot) (contracts/Baal.sol#986)
- State variables written after the call(s): - \_burnShares(msg.sender,sharesToBurn) (contracts/Baal.sol#667) - balanceOf[from] -= shares (contracts/Baal.sol#938) - \_burnShares(msg.sender,sharesToBurn) (contracts/Baal.sol#667) - checkpoints[delegatee][ncheckpoints - 1].votes = newVotes (contracts/Baal.sol#799) - checkpoints[delegatee][ncheckpoints] = Checkpoint(timeStamp,newVotes) (contracts/Baal.sol#801-804) - \_burnShares(msg.sender,sharesToBurn) (contracts/Baal.sol#667) - numCheckpoints[delegatee] = nCheckpoints + 1 (contracts/Baal.sol#805)
- Reentrancy in Baal.setUp(bytes) (contracts/Baal.sol#287-344):
- External calls: - lootToken.setUp(string(abi.encodePacked(\_name, LOOT)),string(abi.encodePacked(\_symbol,-LOOT))) (contracts/Baal.sol#302-305)
- State variables written after the call(s): - multisendLibrary = \_multisendLibrary (contracts/Baal.sol#307) - status = 1 (contracts/Baal.sol#343)
- Reentrancy in Loot.transferFrom(address,address,uint256) (contracts/LootERC20.sol#71-84):
- External calls: - \_transfer(from,to,amount) (contracts/LootERC20.sol#76) - require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.lootPaused(),!transferable) (contracts/LootERC20.sol#158-163)
- State variables written after the call(s): - \_approve(from,msg.sender,currentAllowance - amount) (contracts/LootERC20.sol#80) - \_allowances[owner][spender] = amount (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#318)

## [Reentrancy Vulnerabilities 3](https://github.com/crytic/slither/wiki/Detector-Documentation#reentrancy-vulnerabilities-3)

- Reentrancy in Baal.\_burnLoot(address,uint256) (contracts/Baal.sol#985-988):
- External calls: - lootToken.burn(from,loot) (contracts/Baal.sol#986)
- Event emitted after the call(s): - TransferLoot(from,address(0),loot) (contracts/Baal.sol#987)
- Reentrancy in Baal.\_mintLoot(address,uint256) (contracts/Baal.sol#964-967):
- External calls: - lootToken.mint(to,loot) (contracts/Baal.sol#965)
- Event emitted after the call(s): - TransferLoot(address(0),to,loot) (contracts/Baal.sol#966)
- Reentrancy in Baal.\_ragequit(address,uint256,uint256,address[]) (contracts/Baal.sol#651-686):
- External calls: - \_burnLoot(msg.sender,lootToBurn) (contracts/Baal.sol#662) - lootToken.burn(from,loot) (contracts/Baal.sol#986)
- Event emitted after the call(s): - DelegateVotesChanged(delegatee,oldVotes,newVotes) (contracts/Baal.sol#809) - \_burnShares(msg.sender,sharesToBurn) (contracts/Baal.sol#667) - Ragequit(msg.sender,to,lootToBurn,sharesToBurn,tokens) (contracts/Baal.sol#685) - Transfer(from,address(0),shares) (contracts/Baal.sol#945) - \_burnShares(msg.sender,sharesToBurn) (contracts/Baal.sol#667)
- Reentrancy in Baal.setUp(bytes) (contracts/Baal.sol#287-344):
- External calls: - lootToken.setUp(string(abi.encodePacked(\_name, LOOT)),string(abi.encodePacked(\_symbol,-LOOT))) (contracts/Baal.sol#302-305)
- Event emitted after the call(s): - SetupComplete(lootPaused,sharesPaused,gracePeriod,votingPeriod,proposalOffering,quorumPercent,sponsorThreshold,minRetentionPercent,name,symbol,guildTokens,totalSupply,totalLoot()) (contracts/Baal.sol#327-341)
- Reentrancy in BaalFactory.summonBaal(bytes) (contracts/Baal.sol#1416-1429):
- External calls: - baal.setUp(initializationParams) (contracts/Baal.sol#1422)
- Event emitted after the call(s): - SummonBaal(address(baal),loot) (contracts/Baal.sol#1426)
- Reentrancy in Loot.transferFrom(address,address,uint256) (contracts/LootERC20.sol#71-84):
- External calls: - \_transfer(from,to,amount) (contracts/LootERC20.sol#76) - require(bool,string)(from == address(0) || (msg.sender == address(baal) && to == address(0)) || ! baal.lootPaused(),!transferable) (contracts/LootERC20.sol#158-163)
- Event emitted after the call(s): - Approval(owner,spender,amount) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#319) - \_approve(from,msg.sender,currentAllowance - amount) (contracts/LootERC20.sol#80)

## [Block Timestamp](https://github.com/crytic/slither/wiki/Detector-Documentation#block-timestamp)

- Baal.submitProposal(bytes,uint32,string) (contracts/Baal.sol#353-410) uses timestamp for comparisons
- Dangerous comparisons: - require(bool,string)(expiration == 0 || expiration > block.timestamp + votingPeriod + gracePeriod,expired) (contracts/Baal.sol#358-362)
- Baal.sponsorProposal(uint32) (contracts/Baal.sol#414-440) uses timestamp for comparisons
- Dangerous comparisons: - require(bool,string)(prop.expiration == 0 || prop.expiration > block.timestamp + votingPeriod + gracePeriod,expired) (contracts/Baal.sol#419-423)
- Baal.processProposal(uint32,bytes) (contracts/Baal.sol#521-575) uses timestamp for comparisons
- Dangerous comparisons: - prop.expiration != 0 && prop.expiration < block.timestamp (contracts/Baal.sol#548)
- Baal.cancelProposal(uint32) (contracts/Baal.sol#596-608) uses timestamp for comparisons
- Dangerous comparisons: - require(bool,string)(msg.sender == prop.sponsor || getPriorVotes(prop.sponsor,block.timestamp - 1) < sponsorThreshold || isGovernor(msg.sender),!cancellable) (contracts/Baal.sol#599-605)
- Baal.delegateBySig(address,uint256,uint256,bytes) (contracts/Baal.sol#699-729) uses timestamp for comparisons
- Dangerous comparisons: - require(bool,string)(deadline == 0 || deadline < block.timestamp,expired) (contracts/Baal.sol#726)
- Baal.\_writeCheckpoint(address,uint256,uint256,uint256) (contracts/Baal.sol#785-810) uses timestamp for comparisons
- Dangerous comparisons: - nCheckpoints != 0 && checkpoints[delegatee][ncheckpoints - 1].fromTimeStamp == timeStamp (contracts/Baal.sol#795-797)
- Baal.permit(address,address,uint256,uint256,bytes) (contracts/Baal.sol#1087-1126) uses timestamp for comparisons
- Dangerous comparisons: - require(bool,string)(block.timestamp <= deadline,expired) (contracts/Baal.sol#1122)
- Baal.state(uint32) (contracts/Baal.sol#1193-1227) uses timestamp for comparisons
- Dangerous comparisons: - prop.id == 0 (contracts/Baal.sol#1195) - prop.votingStarts == 0 (contracts/Baal.sol#1203) - block.timestamp <= prop.votingEnds (contracts/Baal.sol#1207) - block.timestamp <= prop.graceEnds (contracts/Baal.sol#1211) - prop.noVotes >= prop.yesVotes (contracts/Baal.sol#1215)
- Baal.getPriorVotes(address,uint256) (contracts/Baal.sol#1256-1284) uses timestamp for comparisons
- Dangerous comparisons: - require(bool,string)(timeStamp < block.timestamp,!determined) (contracts/Baal.sol#1261) - checkpoints[account][ncheckpoints - 1].fromTimeStamp <= timeStamp (contracts/Baal.sol#1268-1269) - checkpoints[account][0].fromTimeStamp > timeStamp (contracts/Baal.sol#1271) - cp.fromTimeStamp == timeStamp (contracts/Baal.sol#1278) - cp.fromTimeStamp < timeStamp (contracts/Baal.sol#1279)
- Loot.permit(address,address,uint256,uint256,bytes) (contracts/LootERC20.sol#106-145) uses timestamp for comparisons
- Dangerous comparisons: - require(bool,string)(block.timestamp <= deadline,expired) (contracts/LootERC20.sol#141)

## [Assembly Usage](https://github.com/crytic/slither/wiki/Detector-Documentation#assembly-usage)

- Executor.execute(address,uint256,bytes,Enum.Operation,uint256) (node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#8-26) uses assembly - INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#17-19) - INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#22-24)
- Address.verifyCallResult(bool,bytes,string) (node_modules/@openzeppelin/contracts/utils/Address.sol#201-221) uses assembly - INLINE ASM (node_modules/@openzeppelin/contracts/utils/Address.sol#213-216)
- ECDSA.tryRecover(bytes32,bytes) (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#57-86) uses assembly - INLINE ASM (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#67-71) - INLINE ASM (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#78-81)
- CloneFactory.createClone(address) (contracts/Baal.sol#32-47) uses assembly - INLINE ASM (contracts/Baal.sol#34-46)
- console.\_sendLogPayload(bytes) (node_modules/hardhat/console.sol#7-14) uses assembly - INLINE ASM (node_modules/hardhat/console.sol#10-13)

## [Assembly Usage](https://github.com/crytic/slither/wiki/Detector-Documentation#assembly-usage)

- MultiSend.multiSend(bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#26-65) uses assembly - INLINE ASM (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#29-64)

## [Different Pragma Directives are Used](https://github.com/crytic/slither/wiki/Detector-Documentation#different-pragma-directives-are-used)

- Different versions of Solidity are used: - Version used: ['>=0.4.22<0.9.0', '>=0.7.0<0.9.0', '>=0.8.0', '^0.8.0', '^0.8.1'] - >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#2) - >=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#2) - ^0.8.0 (node_modules/@openzeppelin/contracts/access/Ownable.sol#4) - ^0.8.0 (node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#4) - ^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#4) - ^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#4) - ^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#4) - ^0.8.1 (node_modules/@openzeppelin/contracts/utils/Address.sol#4) - ^0.8.0 (node_modules/@openzeppelin/contracts/utils/Context.sol#4) - ^0.8.0 (node_modules/@openzeppelin/contracts/utils/Strings.sol#4) - ^0.8.0 (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#4) - >=0.8.0 (contracts/Baal.sol#10) - >=0.8.0 (contracts/LootERC20.sol#1) - >=0.8.0 (contracts/mock/MockBaal.sol#2) - >=0.8.0 (contracts/tools/ShamanMinter.sol#2) - >=0.8.0 (contracts/tools/TributeEscrow.sol#2) - >=0.4.22<0.9.0 (node_modules/hardhat/console.sol#2)

## [Costly Operations Inside a Loop](https://github.com/crytic/slither/wiki/Detector-Documentation#costly-operations-inside-a-loop)

- Baal.\_mintShares(address,uint256) (contracts/Baal.sol#901-919) has costly operations inside a loop: - totalSupply += shares (contracts/Baal.sol#912)
- Baal.\_burnShares(address,uint256) (contracts/Baal.sol#937-946) has costly operations inside a loop: - totalSupply -= shares (contracts/Baal.sol#940)
- Baal.unsetGuildTokens(uint256[]) (contracts/Baal.sol#1018-1029) has costly operations inside a loop: - guildTokens.pop() (contracts/Baal.sol#1026)

## [Dead Code](https://github.com/crytic/slither/wiki/Detector-Documentation#dead-code)

- Baal.\_safeTransferFrom(address,address,address,uint256) (contracts/Baal.sol#1391-1404) is never used and should be removed

## [Incorrect Versions of Solidity](https://github.com/crytic/slither/wiki/Detector-Documentation#incorrect-versions-of-solidity)

- Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/base/Executor.sol#2) is too complex
- Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/common/Enum.sol#2) is too complex
- Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/access/Ownable.sol#4) allows old versions
- Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/proxy/utils/Initializable.sol#4) allows old versions
- Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#4) allows old versions
- Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/IERC20.sol#4) allows old versions
- Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/token/ERC20/extensions/IERC20Metadata.sol#4) allows old versions
- Pragma version^0.8.1 (node_modules/@openzeppelin/contracts/utils/Address.sol#4) allows old versions
- Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/utils/Context.sol#4) allows old versions
- Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/utils/Strings.sol#4) allows old versions
- Pragma version^0.8.0 (node_modules/@openzeppelin/contracts/utils/cryptography/ECDSA.sol#4) allows old versions
- Pragma version>=0.8.0 (contracts/Baal.sol#10) allows old versions
- Pragma version>=0.8.0 (contracts/LootERC20.sol#1) allows old versions
- Pragma version>=0.8.0 (contracts/mock/MockBaal.sol#2) allows old versions
- Pragma version>=0.8.0 (contracts/tools/ShamanMinter.sol#2) allows old versions
- Pragma version>=0.8.0 (contracts/tools/TributeEscrow.sol#2) allows old versions
- Pragma version>=0.4.22<0.9.0 (node_modules/hardhat/console.sol#2) is too complex
- Pragma version>=0.7.0<0.9.0 (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#2) is too complex
- Pragma version>=0.8.0 (contracts/mock/TestERC20.sol#2) allows old versions
- Pragma version>=0.8.0 (contracts/tools/RageQuitBank.sol#2) allows old versions

## [Low Level Calls](https://github.com/crytic/slither/wiki/Detector-Documentation#)

- Low level call in Address.sendValue(address,uint256) (node_modules/@openzeppelin/contracts/utils/Address.sol#60-65): - (success) = recipient.call{value: amount}() (node_modules/@openzeppelin/contracts/utils/Address.sol#63)
- Low level call in Address.functionStaticCall(address,bytes,string) (node_modules/@openzeppelin/contracts/utils/Address.sol#157-166): - (success,returndata) = target.staticcall(data) (node_modules/@openzeppelin/contracts/utils/Address.sol#164)
- Low level call in Address.functionDelegateCall(address,bytes,string) (node_modules/@openzeppelin/contracts/utils/Address.sol#184-193): - (success,returndata) = target.delegatecall(data) (node_modules/@openzeppelin/contracts/utils/Address.sol#191)
- Low level call in Baal.\_ragequit(address,uint256,uint256,address[]) (contracts/Baal.sol#651-686): - (balanceData) = tokens[i].staticcall(abi.encodeWithSelector(0x70a08231,address(this))) (contracts/Baal.sol#671-673)
- Low level call in Baal.\_safeTransfer(address,address,uint256) (contracts/Baal.sol#1376-1388): - (success,data) = token.call(abi.encodeWithSelector(0xa9059cbb,to,amount)) (contracts/Baal.sol#1381-1383)
- Low level call in Baal.\_safeTransferFrom(address,address,address,uint256) (contracts/Baal.sol#1391-1404): - (success,data) = token.call(abi.encodeWithSelector(0x23b872dd,from,to,amount)) (contracts/Baal.sol#1397-1399)

## [Missing Inheritance](https://github.com/crytic/slither/wiki/Detector-Documentation#missing-inheritance)

- Loot (contracts/LootERC20.sol#15-165) should inherit from ILoot (contracts/Baal.sol#18-28)

## [Conformance-to Solidity Naming Conventions](https://github.com/crytic/slither/wiki/Detector-Documentation#conformance-to-solidity-naming-conventions)

- Parameter Baal.setUp(bytes).\_initializationParams (contracts/Baal.sol#287) is not in mixedCase
- Parameter Baal.setShamans(address[],uint256[]).\_shamans (contracts/Baal.sol#819) is not in mixedCase
- Parameter Baal.setShamans(address[],uint256[]).\_permissions (contracts/Baal.sol#820) is not in mixedCase
- Parameter Baal.setGuildTokens(address[]).\_tokens (contracts/Baal.sol#1000) is not in mixedCase
- Parameter Baal.unsetGuildTokens(uint256[]).\_tokenIndexes (contracts/Baal.sol#1018) is not in mixedCase
- Parameter Baal.setGovernanceConfig(bytes).\_governanceConfig (contracts/Baal.sol#1033) is not in mixedCase
- Parameter Baal.hashOperation(bytes).\_transactions (contracts/Baal.sol#1366) is not in mixedCase
- Parameter MockBaal.mintLoot(address,uint256).\_to (contracts/mock/MockBaal.sol#26) is not in mixedCase
- Parameter MockBaal.mintLoot(address,uint256).\_amount (contracts/mock/MockBaal.sol#26) is not in mixedCase
- Parameter MockBaal.burnLoot(address,uint256).\_from (contracts/mock/MockBaal.sol#30) is not in mixedCase
- Parameter MockBaal.burnLoot(address,uint256).\_amount (contracts/mock/MockBaal.sol#30) is not in mixedCase
- Parameter ShamanMinter.init(address).\_baal (contracts/tools/ShamanMinter.sol#7) is not in mixedCase
- Contract console (node_modules/hardhat/console.sol#4-1532) is not in CapWords
- Parameter RageQuitBank.init(address).\_baal (contracts/tools/RageQuitBank.sol#9) is not in mixedCase

## [Too Many Digits](https://github.com/crytic/slither/wiki/Detector-Documentation#too-many-digits)

- CloneFactory.createClone(address) (contracts/Baal.sol#32-47) uses literals with too many digits: - mstore(uint256,uint256)(clone_createClone_asm_0,0x3d602d80600a3d3981f3363d3d373d3d3d363d73000000000000000000000000) (contracts/Baal.sol#36-39)
- CloneFactory.createClone(address) (contracts/Baal.sol#32-47) uses literals with too many digits: - mstore(uint256,uint256)(clone_createClone_asm_0 + 0x28,0x5af43d82803e903d91602b57fd5bf30000000000000000000000000000000000) (contracts/Baal.sol#41-44)
- console.slitherConstructorConstantVariables() (node_modules/hardhat/console.sol#4-1532) uses literals with too many digits: - CONSOLE_ADDRESS = address(0x000000000000000000636F6e736F6c652e6c6f67) (node_modules/hardhat/console.sol#5)

## [State Variables that Could be Declared Constant](https://github.com/crytic/slither/wiki/Detector-Documentation#state-variables-that-could-be-declared-constant)

- RageQuitBank.lootRate (contracts/tools/RageQuitBank.sol#6) should be constant
- RageQuitBank.shareRate (contracts/tools/RageQuitBank.sol#7) should be constant

## [Public Function that Could be Declared External](https://github.com/crytic/slither/wiki/Detector-Documentation#public-function-that-could-be-declared-external)

- renounceOwnership() should be declared external: - Ownable.renounceOwnership() (node_modules/@openzeppelin/contracts/access/Ownable.sol#54-56)
- transferOwnership(address) should be declared external: - Ownable.transferOwnership(address) (node_modules/@openzeppelin/contracts/access/Ownable.sol#62-65)
- name() should be declared external: - ERC20.name() (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#62-64) - Loot.name() (contracts/LootERC20.sol#57-59)
- symbol() should be declared external: - ERC20.symbol() (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#70-72) - Loot.symbol() (contracts/LootERC20.sol#62-64)
- decimals() should be declared external: - ERC20.decimals() (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#87-89)
- totalSupply() should be declared external: - ERC20.totalSupply() (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#94-96)
- balanceOf(address) should be declared external: - ERC20.balanceOf(address) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#101-103)
- transfer(address,uint256) should be declared external: - ERC20.transfer(address,uint256) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#113-117)
- approve(address,uint256) should be declared external: - ERC20.approve(address,uint256) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#136-140)
- transferFrom(address,address,uint256) should be declared external: - ERC20.transferFrom(address,address,uint256) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#158-167) - Loot.transferFrom(address,address,uint256) (contracts/LootERC20.sol#71-84)
- increaseAllowance(address,uint256) should be declared external: - ERC20.increaseAllowance(address,uint256) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#181-185)
- decreaseAllowance(address,uint256) should be declared external: - ERC20.decreaseAllowance(address,uint256) (node_modules/@openzeppelin/contracts/token/ERC20/ERC20.sol#201-210)
- setUp(bytes) should be declared external: - Baal.setUp(bytes) (contracts/Baal.sol#287-344)
- getProposalStatus(uint32) should be declared external: - Baal.getProposalStatus(uint32) (contracts/Baal.sol#1232-1234)
- getGuildTokens() should be declared external: - Baal.getGuildTokens() (contracts/Baal.sol#1288-1290)
- setUp(string,string) should be declared external: - Loot.setUp(string,string) (contracts/LootERC20.sol#47-54)
- mint(address,uint256) should be declared external: - Loot.mint(address,uint256) (contracts/LootERC20.sol#89-91)
- burn(address,uint256) should be declared external: - Loot.burn(address,uint256) (contracts/LootERC20.sol#96-98)
- submitTributeProposal(Baal,address,uint256,uint256,uint256,address,uint32,string) should be declared external: - TributeEscrow.submitTributeProposal(Baal,address,uint256,uint256,uint256,address,uint32,string) (contracts/tools/TributeEscrow.sol#89-115)
- multiSend(bytes) should be declared external: - MultiSend.multiSend(bytes) (node_modules/@gnosis.pm/safe-contracts/contracts/libraries/MultiSend.sol#26-65)
