# javafx-registration-app

 public void start(Stage primaryStage) {

        GridPane grid = new GridPane();
        grid.setPadding(new Insets(20));
        grid.setVgap(10);
        grid.setHgap(10);

        
        Label nameLabel = new Label("Student Name:");
        Label courseLabel = new Label("Course Code:");
        Label statusLabel = new Label();

        
        TextField nameField = new TextField();

        
        ComboBox<String> courseCombo = new ComboBox<>();
        courseCombo.getItems().addAll("CMP 269", "CMP 167", "CMP 338", "MAT 172");
        courseCombo.setPromptText("Select Course");

        
        Button registerButton = new Button("Register");

        
        registerButton.setOnAction(e -> {
            String name = nameField.getText();
            String course = courseCombo.getValue();

            if (name.isEmpty() || course == null) {
                statusLabel.setText("Please enter name and select a course.");
            } else {
                statusLabel.setText("Registration Successful for " 
                        + name + " in " + course + "!");
            }
        });

      
        grid.add(nameLabel, 0, 0);
        grid.add(nameField, 1, 0);
        grid.add(courseLabel, 0, 1);
        grid.add(courseCombo, 1, 1);
        grid.add(registerButton, 1, 2);
        grid.add(statusLabel, 1, 3);

        Scene scene = new Scene(grid, 400, 250);
        primaryStage.setTitle("Lehman Course Registration");
        primaryStage.setScene(scene);
        primaryStage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
