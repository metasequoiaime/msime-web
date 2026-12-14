# Agent Note: 鸿蒙下载入口与 GitHub 发布版本分别展示

Status: implemented

## Problem

[msime #11996](https://github.com/metasequoiaime/msime/issues/11996) 的官网 HarmonyOS 下载卡和安装按钮从 GitHub 清单取得版本。官网显示 0.5.0，按钮和二维码指向的华为尝鲜任务在公开页面显示 0.3.2（3002），报告者截图中的 AppTest 客户端显示 0.4.0（4000）。0.5.0 的 GitHub 发布成功后，同一次运行的华为提交因资料请求被拒。后续工作流只确认补传已提交审核，没有给出新邀请地址。

## Decision

选择卡标明 AppTest，操作文字写为打开测试邀请，GitHub 的版本号单独标注来源。下载清单仍由发布自动化更新，已核实的现有邀请链接和手动加入方式可照常使用。

## Alternatives considered

- **在下载卡写死华为页面显示的 0.3.2。** 这一值是公开邀请任务的版本，报告者的账号已经见到另一个测试版本。把单次观测放进静态清单会让不同账号看到的实际版本再次与页面承诺不符。

## Consequences

GitHub 版本更新时，安装入口不会再暗示华为同时提供该版本。面向 0.5.0 的邀请需要通过华为发布状态核对后再更新。

## Verification

用公开华为网页复现固定邀请的版本差异。简繁下载页的静态产物检查要求 HarmonyOS 卡显示 AppTest，仍提供加入说明且没有 HAP 下载入口。
