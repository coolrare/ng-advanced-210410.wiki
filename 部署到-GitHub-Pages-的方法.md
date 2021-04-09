1. 加入 [angular-cli-ghpages](https://www.npmjs.com/package/angular-cli-ghpages) 套件

    ```sh
    ng add angular-cli-ghpages
    ```

2. 確認專案已經先 push 到 GitHub

    ```sh
    git remote -v
    ```

3. 執行部署命令

    ```sh
    ng deploy --base-href=/ng-advanced-210410/
    ```

4. 測試網站

    ```txt
    https://coolrare.github.io/ng-advanced-210410/
    ```