In Vuetify 2.x, **v-layout** and **v-flex** are replaced by **v-row** and **v-col** respectively. To center the content both vertically and horizontally, we have to instruct the **v-row** component to do it:

    <v-container fill-height>
        <v-row justify="center" align="center">
            <v-col cols="12" sm="4">
                Centered both vertically and horizontally
            </v-col>
        </v-row>
    </v-container>

- `align="center"` will center the content vertically **inside the row**
- `justify="center"` will center the content horizontally **inside the row**
- `fill-height` will center the whole content **compared to the page**.

Source: https://stackoverflow.com/a/59089655/3315164