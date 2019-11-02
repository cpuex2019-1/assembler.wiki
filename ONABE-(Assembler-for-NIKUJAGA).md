# 概要

NIKUJAGAのアセンブリコードを機械語に変換するアセンブラ

命令セット: [Specification of NIKUJAGA Architecture](https://github.com/cpuex2019-1/core/wiki)

シミュレータ: [simulator (mipsim)](https://github.com/cpuex2019-1/simulator)

# version
## 3.3
* NOP命令のバグを修正

## 3.2
* 忘れていたOUTFへの対応

## 3.1
* FNEGへの対応

## 3.0
* 浮動小数点レジスタに対応
* input, output, 浮動小数点演算に対応
* 即値の下限, 上限を超えた時にエラー出力
* stoi の範囲外エラーに対応

## 2.0
* 浮動小数点用の算術演算に対応
* シミュレータと同様の出力になるようになるべく変更
* オペランドの数が多かった時にエラーを出力
## 1.0
* すべての命令を.coeファイルに変換可能に（16進数)
* 人力での`test/test.s`の結果のチェック

