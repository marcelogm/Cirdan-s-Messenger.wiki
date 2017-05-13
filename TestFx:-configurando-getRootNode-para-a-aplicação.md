Diferente do normal, a aplicação carrega o _Stage_ através de um gerenciador de _stages_ (**[UStage](https://github.com/marcelogm/Cirdan-s-Messenger/blob/master/C%C3%ADrdans%20Client/src/util/UStage.java)**).

Para gerar um _Parent_ para a função "**protected Parent getRootNode()**", deve-se recuperar o _Parent_ a partir do gerenciador, uma vez que ele precisa ser instanciado para funcionar no carregamento de novas telas.

Segue um exemplo do **getRootNode** funcionando corretamente:
```Java
    @Override
    protected Parent getRootNode() {
        Main.DEBUG = false;
        UStage smanager = UStage.getInstance();
        smanager.setStage(stage);
        try {
            smanager.loadScene("GLogin");
        } catch (IOException ex) {
            Logger.getLogger(FirstUsageTest.class.getName()).log(Level.SEVERE, null, ex);
        }
        smanager.showStage("Círdan's Messenger Login", false);
        Parent root = smanager.getStage().getScene().getRoot();
        smanager.getStage().getScene().setRoot(new Region());
        return root;
    }
```
