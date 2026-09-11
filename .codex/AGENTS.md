## Personal Rules

### Commit policy
- commit メッセージには、後から会話履歴なしで変更を振り返り、commit の整理・履歴改変を判断できるよう、変更内容・目的・判断理由・検証結果を残すこと。依存関係・制約・残作業があれば明記すること
- commit は個別の指示を待たず、依頼された作業の意味のある区切りで、変更範囲と必要な検証を確認して適宜実施すること。無関係な既存の変更は含めず、明示的な保留指示がある場合は従うこと
- ローカル commit は署名不要とし、通常は `git commit --no-gpg-sign` を使って署名の認証待ちで Agent の作業を止めないこと
- commit メッセージに AI / Agent / ツール名や「AIを使用した」「生成した」などの記述を含めないこと
- `git push` 前に、push 対象の commit が署名済みで検証可能であることを確認すること。ただし、ユーザーの明示的な指示または適用されるドキュメントに署名なしでの push を許可する記述がある場合は、その範囲で署名なしの push を認めること
- commit 作成・分割・メッセージ・署名確認の具体手順は `~/.agents/skills/git-commit/SKILL.md` に従うこと

### Git hooks
- repository に署名検証用の pre-push hook がある場合は有効化して使うこと。署名なしの push が許可されている場合は、hook が提供する署名チェック限定の例外手段を使い、無関係なチェックは維持すること

### Branch workflow
- version 番号の付いた作業では、対象 version の branch 上で作業すること
- main で version branch より先行して作業しないこと
- 作業開始前に現在 branch を確認し、必要なら対象 version branch に切り替えてから変更すること
