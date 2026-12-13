# rclone-infra-dsg-backup

Este app OAuth é usado exclusivamente pelo rclone para fazer backup de arquivos de infraestrutura no Google Drive.

O app solicita apenas o escopo drive.file, ou seja, só acessa os arquivos e pastas que ele próprio criou ou que o usuário abriu com ele. Nenhum outro arquivo do Google Drive é lido ou alterado.

[Política de Privacidade](privacy.html)
